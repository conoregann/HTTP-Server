# HTTP Server

A small asynchronous HTTP server in C++17 and Boost.Asio, built to learn non-blocking I/O and connection lifetimes.

It answers every request with the same HTML page, then closes the connection. It does not parse requests, route or serve files.

## How it works

- `main.cpp` runs one `io_context` on a thread per CPU core.
- `Server` accepts connections asynchronously and starts a `Session` for each.
- `Session` reads once, writes the response and shuts the socket down. `shared_from_this` keeps it alive until its last callback finishes.

## Build and run

Requires a C++17 compiler, CMake 3.14+ and Boost. On macOS: `brew install cmake boost`.

```sh
cmake -S . -B build
cmake --build build
./build/web_server 8080
```

Then, in another terminal:

```sh
curl -v http://localhost:8080
```

## Possible next steps

- Read until the end of the headers instead of assuming one read is enough.
- Parse the method and path, and return `400` and `404` where they apply.
- Add timeouts, keep-alive and a clean shutdown on `Ctrl-C`.
- Add automated tests.

[Security](SECURITY.md) · [MIT licence](LICENSE)
