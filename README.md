# ComfyUI AdvancedRefluxControl

把参考图的视觉特征加入生成条件。简单模式直接调节图像强度，Redux Advanced 还可用蒙版指定参考区域，调整裁切边距、降采样方式和权重。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["接入参考图与蒙版"] --> B["设置裁切边距"] --> C["调节图像权重"] --> D["输出融合后的条件"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.0.4**　·　**2** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-advancedrefluxcontrol-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **ReduxAdvanced**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [ReduxAdvanced](#node-1) | `ReduxAdvanced` | 8 / 2 | `CONDITIONING` · `IMAGE` · `MASK` |
| [StyleModelApplySimple](#node-2) | `StyleModelApplySimple` | 4 / 0 | `CONDITIONING` |

<a name="node-1"></a>

### ReduxAdvanced

工作流标识 `ReduxAdvanced`　·　菜单 `conditioning/style_model`

```mermaid
flowchart LR
    N["ReduxAdvanced"]
    A["conditioning · CONDITIONING<br/>style_model · STYLE_MODEL<br/>clip_vision · CLIP_VISION<br/>image · IMAGE<br/>另有 4 项"] -->|必填| N
    B["mask · MASK<br/>autocrop_margin · FLOAT"] -->|可选| N
    N -->|输出| Z["CONDITIONING<br/>IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["StyleModelApplySimple"]
    A["conditioning · CONDITIONING<br/>style_model · STYLE_MODEL<br/>clip_vision_output · CLIP_VISION_OUTPUT<br/>image_strength · COMBO"] -->|必填| N
    N -->|输出| Z["CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `conditioning` | `CONDITIONING` | 条件数据 |
| 必填 | `style_model` | `STYLE_MODEL` | — |
| 必填 | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| 必填 | `image_strength` | `COMBO` | 下拉选项 |
| 输出 1 | `CONDITIONING` | `CONDITIONING` | 条件数据 |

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
