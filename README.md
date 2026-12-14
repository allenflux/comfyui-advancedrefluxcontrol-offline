<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="AdvancedRefluxControl · 用蒙版选取参考区域并调节引导权重"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

把参考图的视觉特征加入生成条件。简单模式直接调节图像强度，Redux Advanced 还可用蒙版指定参考区域，调整裁切边距、降采样方式和权重。

## 使用示例

![接入参考图与蒙版 → 设置裁切边距 → 调节图像权重 → 输出融合后的条件](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-advancedrefluxcontrol-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **ReduxAdvanced**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ReduxAdvanced](#node-1) | `ReduxAdvanced` | 8 / 2 | `CONDITIONING` · `IMAGE` · `MASK` |
| [StyleModelApplySimple](#node-2) | `StyleModelApplySimple` | 4 / 0 | `CONDITIONING` |

<a name="node-1"></a>

### ReduxAdvanced

工作流标识 `ReduxAdvanced`　·　菜单 `conditioning/style_model`

![ReduxAdvanced · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `style_model` | `STYLE_MODEL` | — |
| 必填 | `clip_vision` | `CLIP_VISION` | — |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `downsampling_factor` | `FLOAT` | 1 ～ 9 |
| 必填 | `downsampling_function` | `COMBO` | 下拉选项 |
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `weight` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `autocrop_margin` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |
| 输出 2 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 3 | `MASK` | `MASK` | 遮罩 |

<a name="node-2"></a>

### StyleModelApplySimple

工作流标识 `StyleModelApplySimple`　·　菜单 `conditioning/style_model`

![StyleModelApplySimple · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `style_model` | `STYLE_MODEL` | — |
| 必填 | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| 必填 | `image_strength` | `COMBO` | 下拉选项 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-advancedrefluxcontrol-offline

Offline-ready, memory-guarded repackaging of [ComfyUI_AdvancedRefluxControl](https://github.com/kaibioinfo/ComfyUI_AdvancedRefluxControl) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`6` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
