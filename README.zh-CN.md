# glfw

[English](README.md) | 简体中文

面向跨平台窗口管理、输入处理、剪贴板访问、多显示器查询与高精度计时的 GLFW 3.4 动态 FFI 绑定与惯用 Lin 封装。

原始绑定（`src/raw.lin`、`src/raw_constants.lin`、`src/raw_types.lin`、`src/raw_api*.lin`）基于官方上游 `GLFW/glfw3.h`（`GLFW 3.4.0`，Zlib/libpng 许可证，存于 `headers/GLFW/glfw3.h`）通过 `bindgen --mode dynamic` 拆分为模块化绑定，运行时基于 [`dynload`](https://github.com/lin-community/dynload)（`>= 0.1.7`）与 `core.alloc` 动态加载（零链接期 C 工具链依赖）。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 安装

```toml
[dependencies]
"lin-community/glfw" = "0.2.3"
```

## 特性

- **动态加载（`dynload`）**：运行时按跨平台候选列表加载 `glfw3`（`glfw3.dll` / `libglfw.so.3` / `libglfw.3.dylib`），支持 `LIN_GLFW_LIB` 环境变量覆盖。
- **惯用 `defer` 生命周期**：`Glfw.Init()` / `defer g.Terminate()` 与 `g.CreateWindow(...)` / `defer win.Destroy()`，内置幂等清理守卫。
- **窗口提示与属性**：声明式 `WindowHints` 预设（`Default()`、`NoApi()`、`OpenGLCore(major, minor)`）、原始 `WindowHint` / `WindowHintString` 及完整的几何/可见性/焦点/属性控制。
- **事件循环与回调封装**：`PollEvents`、`WaitEvents`、`WaitEventsTimeout`、`PostEmptyEvent`、原始 C 回调设置器（`SetKeyCallback`、`SetMouseButtonCallback`、`SetCursorPosCallback`、`SetScrollCallback`、`SetWindowSizeCallback` 等），以及基于 `ffi.GcHandle` + C 跳板函数的托管 `EventQueue`（`win.EnableEventQueue()`）。
- **剪贴板与高精度计时**：`GetClipboardString` / `SetClipboardString`、`GetTime` / `SetTime`、`GetTimerValue` / `GetTimerFrequency` 与 `TimerTicksToSeconds`。
- **多显示器与 VideoMode 查询**：`GetPrimaryMonitor`、`GetMonitors`、`Monitor.Name`、`Pos`、`Workarea`、`PhysicalSizeMm`、`ContentScale`、`VideoMode` 与 `VideoModes`。
- **结构化错误处理**：`GlfwError` 封装动态加载失败（`ERR_LIBRARY_NOT_FOUND` / `ERR_SYMBOL_NOT_FOUND`）、生命周期守卫、参数校验与原生 `glfwGetError` 错误码。

## 重新生成原始绑定

`src/raw.lin` 使用 [`bindgen`](https://github.com/lin-community/bindgen) 从 `headers/GLFW/glfw3.h` 生成：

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

## 快速示例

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

## 环境变量

- `LIN_GLFW_LIB`：可选，显式指定 `glfw3` 动态库路径（优先于平台默认候选列表）。

## 开发与测试

全部单元测试与无头 `@Bench` 基准均可在无原生 GLFW 动态库的无头环境中运行：

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin test --no-cache --opt speed -v .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 100ms --samples 3 .
```

## 性能基准（`0.2.3`，Lin `0.22.0`，`aarch64-macos`）

执行 `lin bench --opt speed --time 100ms --samples 3 .` 实测结果：

| 基准项 | 中位数 | 均值 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchCandidateLibraryPaths` | `852.8 ns` | `857.0 ns` | `402 B` | `5` |
| `BenchCandidateLibraryPathsOverride` | `602.6 ns` | `606.8 ns` | `305 B` | `4` |

## 上游头文件许可证

`headers/GLFW/glfw3.h` 来自 [GLFW](https://www.glfw.org/)（`3.4.0`），采用 **Zlib/libpng License**（`Copyright (c) 2002-2006 Marcus Geelnard`, `Copyright (c) 2006-2019 Camilla Löwy`）。

## 许可证

Apache-2.0
