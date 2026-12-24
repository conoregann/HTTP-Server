---
name: verify
description: "Check a change to the HTTP server by building it, sending it real requests and trying to break it. Use before calling any code change done, but not for docs alone."
---

There are no automated tests yet, so this is the only check.

1. If CMake can't find Boost in a cloud session: `apt-get update && apt-get install -y libboost-all-dev`.
2. `cmake -S . -B build && cmake --build build`, with no new warnings.
3. Start `./build/web_server 8085` in the background and run `curl -i http://localhost:8085`. Expect `200` and the HTML page.
4. Try to break it: many requests at once, a client that connects and sends nothing, one that disconnects halfway, very large headers, a port already in use. The server must keep answering afterwards.
5. Stop the server. Say what you ran and what it showed.
