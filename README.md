# AdvancedRefluxControl

简体中文 · [English](README.en.md)

## 简介

把参考图的视觉特征加入生成条件。

**主要功能**

- 用蒙版和自动裁切边距限定参考区域
- 自选降采样算法、倍率与图像权重
- 同时输出生成条件、参考图和蒙版

<details>
<summary>常用参数的可选值</summary>

- [ReduxAdvanced](#node-1) · `mode`  
  `center crop (square)` · `keep aspect ratio` · `autocrop with mask`

</details>

<a name="catalog"></a>

[查看全部 2 个节点及接线图](#ports)

## 示例

<details>
<summary>用蒙版限定图像参考区域</summary>

相关节点　[ReduxAdvanced](#node-1)

![用蒙版限定图像参考区域](docs-cn/art/workflow.svg)

![ReduxAdvanced 接线图](docs-cn/art/node-001.svg)

</details>

## ComfyUI 工作流

在画布上添加 [ReduxAdvanced](#node-1)。

用蒙版选取参考图中希望保留的区域，调整裁切边距以控制周围内容的影响，再改变图像权重，比较生成结果与参考图的相似度。

[用参考图引导复古漫画风格 · JSON](simple_workflow.json) · [为 Redux 居中裁剪参考图 · JSON](advanced_workflow.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-advancedrefluxcontrol-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `ReduxAdvanced`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>ReduxAdvanced</summary>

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

</details>

<a name="node-2"></a>

<details>
<summary>StyleModelApplySimple</summary>

工作流标识 `StyleModelApplySimple`　·　菜单 `conditioning/style_model`

![StyleModelApplySimple · 接线图](docs-cn/art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `style_model` | `STYLE_MODEL` | — |
| 必填 | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| 必填 | `image_strength` | `COMBO` | 下拉选项 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

</details>

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
