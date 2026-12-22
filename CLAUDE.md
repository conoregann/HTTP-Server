# HTTP Server

A C++17 and Boost.Asio learning project. The [README](README.md) covers the design and build.

- Build with `cmake -S . -B build && cmake --build build`. Warnings are errors.
- There are no automated tests. Check a change once by running the server and using `curl -v`.
- Every async callback must hold a `shared_ptr` to its `Session`.
- Do what was asked. List other worthwhile work at the end and leave it alone.
- Don't describe the server as supporting something it does not.
