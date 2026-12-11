---
title: "Memory Ownership in Language Bindings: GSoC 2026 Final Report"
layout: post
excerpt: "CppInterOp can now tell a language binding who owns the memory a C++ function returns or takes. I explain how ownership is represented, gathered from annotations and static analysis, and used by CppJIT to free C++ objects from Python correctly."
sitemap: false
banner_image: /images/blog/gsoc26-kerem-sahin-memory-ownership.png
author: Kerem Şahin
permalink: blogs/gsoc26_kerem_sahin_final/
date: 2026-12-10
tags: [gsoc, cppinterop, cppjit, clang, memory-management]
---

Consider a C++ function that creates an object and a Python function that calls it:

```cpp
Klass* allocateKlass() {
  return new Klass;
}
```

```python
import cppjit

def foo():
    obj = cppjit.gbl.allocateKlass()

foo()  # memory leak
```

When `foo` returns, Python drops `obj`, but the `Klass` object stays in memory.
CppJIT cannot know that the caller owns the returned pointer, so it does not
free it. The C++ code contains this information, but nothing in the stack
exposed it to the binding layer.

During Google Summer of Code 2026, I worked with Vipul Cariappa, Aaron Jomy, and Vassil Vassilev
on this problem. I added a representation of memory
ownership to CppInterOp, two ways to fill it (annotations and static analysis),
and the CppJIT changes that use it. With these changes, the example above
frees the object, with the correct deallocator.

## Who frees this object?

[CppInterOp](https://github.com/compiler-research/CppInterOp) provides C++
reflection and interoperability APIs on top of Clang and its interpreters
(clang-repl and Cling). [CppJIT](https://github.com/compiler-research/CppJIT),
the successor of [cppyy](https://github.com/wlav/cppyy), uses CppInterOp to
call C++ from Python without glue code, and it powers the Python interface of
[ROOT](https://github.com/root-project/root).

A language with a garbage collector must know who owns an object that comes
from C++. Should the caller free it? Is it only borrowed? If the binding
guesses wrong, the result is a memory leak or a double free.

## Three questions about a pointer

Before this project, CppInterOp had no way to express how a function treats
memory. The built-in Clang and GCC attributes lose details that a binding needs
to free memory correctly. I added enum-based types that record three things:

- **Allocation:** whether a returned pointer comes from `malloc`, `new`,
  `new[]` or `operator new`. Memory from `malloc` and `operator new` is not
  initialized, because no constructor runs on it. A binding must therefore
  release it without running a destructor. The representation can also say
  that a function returns existing memory, or that its behaviour cannot be
  decided. For example, a function can return new memory on one path and a
  pointer to a global on another.
- **Deallocation:** for each parameter, whether the function releases it with
  `delete`, `delete[]` or `free`. This is recorded per parameter, because a
  function can release one argument and only borrow another.
- **Ownership behaviour:** whether a function returns ownership to its caller,
  takes ownership of an argument, or holds on to it. This mirrors Clang's
  existing ownership attributes.

## Asking the author first

The author of the code is the most reliable source of ownership information.
CppInterOp now reads it from several kinds of annotations:

- **Clang's built-in ownership attributes**, which some libraries already use.
- **Custom annotations** that carry the full allocation or deallocation kind,
  optionally for a specific parameter:

  ```cpp
  [[clang::annotate("cppAllocMalloc")]]
  Buffer* make_buffer(size_t n);   // returns memory from malloc

  [[clang::annotate("cppDeallocDelete", 1)]]
  void destroyKlass(Klass* obj);   // releases its 1st argument with delete
  ```

- **API Notes**, a separate file that attaches the same information to
  functions in headers you cannot change, such as third-party or system
  libraries.
- **Redeclarations:** you can annotate a later redeclaration of a function
  without changing its original declaration.

## When nobody wrote it down

Most existing code has no annotations, so CppInterOp can also infer ownership
from the function body. When Clang parses C++, it builds an Abstract Syntax
Tree (AST). The analyzers walk the AST of a function body. They track what the
function allocates and returns, and which parameters it releases.

- When the function calls another function, the analyzer follows the call into
  its body and maps the result back onto the caller's parameters.
- The analyzer merges the results of different control-flow branches. If the
  branches disagree, it reports the function as undecidable.
- Memoization handles recursive functions and call cycles, so the analysis
  always terminates.
- Annotations have priority. If a called function has no body but has an
  annotation, the analyzer uses the annotation.

The analysis is conservative by design. When it is not sure, it says so,
because a wrong answer can cause a double free, which is more dangerous than a
memory leak. I ran the analyzers on thousands of `libc` and STL functions to
check the results on real-world code.

The LLVM optimizer already runs detailed analyses on functions at the IR level.
A future goal is to use their results as another source of ownership
information.

## Letting Python free C++ objects

When a Python call returns a C++ object, CppJIT wraps it in a Python *proxy*
object. When Python no longer references the proxy, CppJIT decides whether to
free the C++ object. Before this project, CppJIT could not tell that Python
owns a returned object unless the user marked it by hand. When Python did own
an object, CppJIT freed it with a plain `delete`, whatever the allocation kind.

### The right deallocator, and no double free

Annotations now decide whether Python owns a returned object. The proxy
remembers how the memory was allocated and releases it the same way:
`delete[]`, `free`, or raw deallocation without a destructor. When a
Python-owned object goes to a function that takes ownership, CppJIT gives
ownership back to C++. This prevents a double free:

```cpp
[[clang::annotate("cppDeallocDelete", 1)]]
inline void deallocateKlass(Klass* obj) {
  delete obj;
}
```

```python
def bar():
    obj = cppjit.gbl.allocateKlass()
    cppjit.gbl.deallocateKlass(obj)

bar()  # no double free: deallocateKlass took ownership of obj
```

Arguments match the annotated parameter whether you pass them by position or by
keyword. This works for member functions, static methods and free functions.

### Turning the analyzer on

When a function has no annotation, CppJIT can use the static analyzers. The
analyzer only infers, so it is off by default, and
`cppjit.use_memory_analyzer(True)` turns it on. Annotations always have
priority over the analyzer. With the analyzer on, the first example in this
post no longer leaks:

```python
cppjit.use_memory_analyzer(True)
foo()  # allocateKlass returns `new Klass`, so Python frees it with delete
```

## What it costs

Ownership handling is not free. The CppJIT benchmark suite counts the
instructions of each call with callgrind. The `first` rows measure the first
call of a function, and the `hot` rows measure repeated calls.

### Every call pays for the check

This benchmark compares CppJIT before and after it started to read ownership
attributes on each call.

```diff
@@                Benchmark Diff (geomean)                @@
##                             before      after      +/- ##
============================================================
  first/callback              593.2 M      593 M   -0.03%
  first/class                 9.325 M    9.326 M   +0.00%
  first/overload              9.323 M    9.348 M   +0.28%
  first/primitive             8.596 M    8.594 M   -0.02%
  first/string                19.57 M     19.6 M   +0.17%
  first/template              11.07 M    11.08 M   +0.09%
  first/template_overload     14.32 M    14.33 M   +0.06%
  hot/callback                7.505 k    7.743 k   +3.17%
- hot/class                   2.583 k    2.818 k   +9.09%
- hot/overload                2.538 k    2.772 k   +9.21%
- hot/primitive               1.897 k    2.075 k   +9.41%
  hot/string                  8.773 k    9.049 k   +3.14%
  hot/template                 4.04 k    4.232 k   +4.75%
- hot/template_overload       2.758 k    2.966 k   +7.53%
============================================================
- Slower                                                  92
+ Faster                                                   0
  Unchanged                                              130
```

The first call did not change, but repeated calls became 3% to 9.4% more
expensive. Each repeated call runs between 149 and 327 more instructions, with
a median of 180. Adding more caching mechanisms to reduce the number of
instructions in repeated calls is one of the future goals.

### The analyzer adds less

This benchmark compares CppJIT with ownership attributes, without and with the
analyzer enabled for every call.

```diff
@@                Benchmark Diff (geomean)                @@
##                            without       with      +/- ##
============================================================
  first/callback              616.4 M    617.6 M   +0.20%
  first/class                 9.581 M    9.597 M   +0.16%
  first/overload              9.606 M    9.615 M   +0.10%
  first/primitive             8.745 M     8.75 M   +0.06%
  first/string                10.08 M    10.08 M   +0.01%
  first/template              11.26 M    11.28 M   +0.14%
  first/template_overload     13.93 M    13.95 M   +0.15%
  hot/callback                8.516 k    8.627 k   +1.30%
  hot/class                   3.129 k    3.207 k   +2.48%
  hot/overload                2.909 k    3.017 k   +3.73%
  hot/primitive               2.289 k    2.334 k   +1.98%
  hot/string                  8.891 k    8.903 k   +0.13%
  hot/template                4.565 k    4.635 k   +1.54%
  hot/template_overload        3.01 k    3.092 k   +2.73%
============================================================
- Slower                                                   3
+ Faster                                                   0
  Unchanged                                              219
```

The analyzer adds less: repeated calls became at most 3.7% more expensive,
and 3 of the 222 benchmarks were reported as slower.

## What's next

The first step is to get the open pull requests merged, so that CppJIT has the
complete memory model. New cases from real code may need more analyzer support.
CppJIT also needs a fast path for functions without ownership information, to
reduce the cost that ownership attributes add to repeated calls.

The original project also included thread safety. My mentors and I removed it
from the scope, because it did not fit the timeline. It is still an important
open area for CppJIT, and I plan to focus my future contributions on it.

## Related links

- [Project proposal](/assets/docs/KeremSahin_CppInterOp2026.pdf)
- [GSoC final report](https://gist.github.com/keremsahn/57c72ed73010e09af84db262c788a85d)
- [Introductory presentation](/assets/presentations/Kerem_Sahin_Implement_CppInterOp_Memory_Ownership_Intro.pdf)
- [Midterm presentation](/assets/presentations/Kerem_Sahin_Implement_CppInterOp_Memory_Ownership_Midterm.pdf)
- [CRCon 2026 slides (Final presentation)](/assets/presentations/2026-11-06-crcon-kerem.pdf)

## Thanks

I would like to thank my mentors Vipul Cariappa, Aaron Jomy and Vassil Vassilev
for their guidance and reviews. I also thank Google, the Compiler Research
Group and CERN-HSF for this opportunity.
