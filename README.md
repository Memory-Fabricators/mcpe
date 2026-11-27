# MCPE 0.6.1 Alpha (but better)

## Changes

- Fixed multiplayer
- Added a direct connect option
- Ported to SDL3
- Migrated to the Meson build system
- Added a username field

## Building from Source

You will need Meson (>=1.12), Ninja and GLESv1 OR Vulkan-capable hardware for the easiest route.

```bash
meson setup build
meson compile -C build
# Start the server
./build/mcpe_dedicated
# Start the client
./build/mcpe_sdl3
```
To build the bundled ANGLE (Vulkan-only) GLES/EGL provider instead of a system
GLESv1 library, configure with `-Dangle=true`. Meson downloads ANGLE and its
pinned dependencies through the wraps in `subprojects/`; no GN, CMake or Bazel
is used.


## HTML/Wasm (Emscripten)

See [docs/emscripten.md](docs/emscripten.md) for the Meson-only web build.
