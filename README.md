# glfw

English | [简体中文](README.zh-CN.md)

GLFW 3.4 dynamic FFI bindings and idiomatic Lin wrappers for cross-platform windowing, input handling, clipboard access, multi-monitor queries, and high-resolution timing.

Raw bindings (`src/raw.lin`, `src/raw_constants.lin`, `src/raw_types.lin`, `src/raw_api*.lin`) are derived from the official upstream `GLFW/glfw3.h` (`GLFW 3.4.0`, Zlib/libpng license, stored in `headers/GLFW/glfw3.h`) using `bindgen --mode dynamic`, backed by [`dynload`](https://github.com/lin-community/dynload) (`>= 0.1.7`) and `core.alloc` (zero link-time C toolchain dependency).

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## Installation

```toml
[dependencies]
"lin-community/glfw" = "0.2.3"
```

## Features

- **Dynamic Loading (`dynload`)**: Loads `glfw3` at runtime with cross-platform candidate resolution (`glfw3.dll` / `libglfw.so.3` / `libglfw.3.dylib`) and `LIN_GLFW_LIB` environment variable override.
- **Idiomatic `defer` Lifecycle**: `Glfw.Init()` / `defer g.Terminate()` and `g.CreateWindow(...)` / `defer win.Destroy()` with idempotent cleanup guards.
- **Window Hints & Attributes**: Declarative `WindowHints` presets (`Default()`, `NoApi()`, `OpenGLCore(major, minor)`), raw `WindowHint` / `WindowHintString`, and full window geometry/visibility/focus/attribute controls.
- **Event Loop & Callback Wrappers**: `PollEvents`, `WaitEvents`, `WaitEventsTimeout`, `PostEmptyEvent`, raw C callback setters (`SetKeyCallback`, `SetMouseButtonCallback`, `SetCursorPosCallback`, `SetScrollCallback`, `SetWindowSizeCallback`, etc.), and a managed `EventQueue` (`win.EnableEventQueue()`) backed by `ffi.GcHandle` + C trampolines.
- **Clipboard & High-Resolution Timing**: `GetClipboardString` / `SetClipboardString`, `GetTime` / `SetTime`, `GetTimerValue` / `GetTimerFrequency`, and `TimerTicksToSeconds`.
- **Multi-Monitor & VideoMode Queries**: `GetPrimaryMonitor`, `GetMonitors`, `Monitor.Name`, `Pos`, `Workarea`, `PhysicalSizeMm`, `ContentScale`, `VideoMode`, and `VideoModes`.
- **Structured Error Handling**: `GlfwError` wraps dynamic load failures (`ERR_LIBRARY_NOT_FOUND` / `ERR_SYMBOL_NOT_FOUND`), lifecycle guards, argument checks, and native `glfwGetError` codes.

## Regenerating Raw Bindings

`src/raw.lin` is generated from `headers/GLFW/glfw3.h` with [`bindgen`](https://github.com/lin-community/bindgen):

```bash
bindgen --mode dynamic \
  -i headers/GLFW/glfw3.h \
  -o src/raw.lin \
  --lib glfw3 \
  --libs glfw3.dll,glfw.dll,libglfw.so.3,libglfw.so,libglfw.3.dylib,libglfw.dylib \
  --env LIN_GLFW_LIB \
  --allow-prefix glfw,GLFW \
  --rename keep
```

## Quick Example

```lin
import glfw

fun main() -> Unit ! glfw.GlfwError {
	if !glfw.IsAvailable() {
		return .Ok(.())
	}

	let g = try glfw.Glfw.Init()
	defer g.Terminate()

	let win = try g.CreateWindowWithHints(1280, 720, "Lin + GLFW", glfw.WindowHints.NoApi())
	defer win.Destroy()

	let events = try win.EnableEventQueue()

	for !win.ShouldClose() {
		g.PollEvents()
		let batch = events.Drain()
		var i: I64 = 0
		for i < batch.Len() {
			match batch[i] {
				.Key(key, _, action, _) => {
					if key == glfw.GLFW_KEY_ESCAPE && action == glfw.GLFW_PRESS {
						win.SetShouldClose(true)
					}
				}
				_ => {}
			}
			i += 1
		}
	}

	.Ok(.())
}
```

## Environment Variables

- `LIN_GLFW_LIB`: Optional explicit path to the `glfw3` shared library (takes precedence over platform defaults).

## Development & Testing

All unit tests and the headless `@Bench` suite run cleanly in headless environments without a native GLFW shared library:

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

## Benchmarks (`0.2.3`, Lin `0.22.0`, `aarch64-macos`)

Measured with `lin bench --opt speed --time 100ms --samples 3 .`:

| Benchmark | Median | Mean | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchCandidateLibraryPaths` | `852.8 ns` | `857.0 ns` | `402 B` | `5` |
| `BenchCandidateLibraryPathsOverride` | `602.6 ns` | `606.8 ns` | `305 B` | `4` |

## Upstream Header License

`headers/GLFW/glfw3.h` is from [GLFW](https://www.glfw.org/) (`3.4.0`), licensed under the **Zlib/libpng License** (`Copyright (c) 2002-2006 Marcus Geelnard`, `Copyright (c) 2006-2019 Camilla Löwy`).

## License

Apache-2.0
