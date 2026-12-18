> **egao1980 fork, kept only for cl-stack.** The stack's `bordeaux-threads`
> package (cl-stack-systems `imports/bordeaux-threads`) is built from branch
> `cl-stack`: sionescu/bordeaux-threads master `a44d59e` (v0.9.4-7) plus the
> Miser port from sionescu/bordeaux-threads#141 (commit `4db7425`, unchanged).
> Version 0.9.4.1.
>
> When #141 is merged: point the import at the upstream commit, publish,
> bump the cl-stack pins, then archive this fork.
> Tracking: egao1980/cl-stack-systems#159.

Bordeaux-Threads is a Common Lisp threading library.

It exposes generic primitives required for synchronization in
multi-threading programming, such as threads, mutexes, semaphores and
condition variables, as well as some atomic operations.

You can read its manual
[here](https://sionescu.github.io/bordeaux-threads/).
