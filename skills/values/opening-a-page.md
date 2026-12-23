# A page the browser tools do not open directly

**Read when:** the page runs only inside an app on a device or an emulator, or
the tool that opens pages refuses a built local file.

- **If the page runs only inside an app on a device or an emulator**, open it
  there — through the platform's remote debugging of its view, or by
  screenshots — and name the engine, its version and the build you read:
  another engine renders the same code differently.
- If the project builds to static files and the tool that opens pages refuses a
  local file, serve the build on the loopback address only, open it there, and
  stop the server afterwards.
