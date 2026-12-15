# AdvancedRefluxControl

[简体中文](README.md) · English

## About

Guide image generation with a masked region of a reference image. Control the crop margin, downsampling method and reference weight.

**Features**

- Limit the reference region with a mask and crop margin
- Choose the downsampling method, scale and image weight
- Return conditioning, reference image and mask together

<details>
<summary>Supported options for common parameters</summary>

- [ReduxAdvanced](#node-1) · `mode`  
  `center crop (square)` · `keep aspect ratio` · `autocrop with mask`

</details>

<a name="catalog"></a>

[Browse all 2 nodes and wiring diagrams](#ports)

## Examples

<details>
<summary>Guide generation with a masked reference</summary>

Nodes · [ReduxAdvanced](#node-1)

![Guide generation with a masked reference (Chinese diagram)](docs-cn/art/workflow.svg)

![ReduxAdvanced wiring diagram](docs-cn/art/node-001.svg)

</details>

## ComfyUI workflow

Start with [ReduxAdvanced](#node-1).

1. Connect the reference and mask.
2. Set the crop margin.
3. Adjust the image weight.
4. Output the combined conditioning.

[Guide a vintage comic style with a reference image · JSON](simple_workflow.json) · [Center-crop a reference image for Redux · JSON](advanced_workflow.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-advancedrefluxcontrol-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `ReduxAdvanced`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

<a name="ports"></a>

## Parameters and wiring

<a name="node-1"></a>

<details>
<summary>ReduxAdvanced</summary>

Workflow ID `ReduxAdvanced` · Menu `conditioning/style_model`

![ReduxAdvanced · wiring diagram](docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `style_model` | `STYLE_MODEL` | — |
| Required | `clip_vision` | `CLIP_VISION` | — |
| Required | `image` | `IMAGE` | Image batch |
| Required | `downsampling_factor` | `FLOAT` | 1 to 9 |
| Required | `downsampling_function` | `COMBO` | Dropdown |
| Required | `mode` | `COMBO` | Dropdown |
| Required | `weight` | `FLOAT` | 0.0 to 1.0 |
| Optional | `mask` | `MASK` | Mask |
| Optional | `autocrop_margin` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |
| Output 2 | `IMAGE` | `IMAGE` | Image batch |
| Output 3 | `MASK` | `MASK` | Mask |

</details>

<a name="node-2"></a>

<details>
<summary>StyleModelApplySimple</summary>

Workflow ID `StyleModelApplySimple` · Menu `conditioning/style_model`

![StyleModelApplySimple · wiring diagram](docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `conditioning` | `CONDITIONING` | Conditioning |
| Required | `style_model` | `STYLE_MODEL` | — |
| Required | `clip_vision_output` | `CLIP_VISION_OUTPUT` | — |
| Required | `image_strength` | `COMBO` | Dropdown |
| Output 1 | `CONDITIONING` | `CONDITIONING` | Conditioning |

</details>

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
