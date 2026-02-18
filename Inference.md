# `unreflectanything inference`

Run the UnReflectAnything model on input image(s) to remove specular reflections. Input can be a file path, a directory of images, or (API only) a tensor. Output is either written to disk or returned as a tensor.

---

## Python API

**CLI equivalent:** The same behavior is available from the shell with [`unreflect inference`](#command-line-interface); see that section for the corresponding options.

```python
def inference(
    input: Union[str, Path, Tensor],
    output: Optional[Union[str, Path]] = None,
    weights_path: Optional[Union[str, Path]] = None,
    config: Optional[Union[str, Path, dict]] = None,
    device: str = "cuda",
    batch_size: int = 4,
    threshold: float = 0.3,
    dilation: int = 40,
    resize_output: bool = True,
    verbose: bool = False,
    model: Optional[Any] = None,
) -> Optional[Tensor]
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `input` | `str`, `Path`, or `Tensor` | required | Image file, directory, or tensor `[B, 3, H, W]` in [0, 1] |
| `output` | `str`, `Path`, or `None` | `None` | If set, results are saved here; if `None`, returns a tensor |
| `weights_path` | `str`, `Path`, or `None` | `None` | Model weights path (default: cache dir). Ignored if `model` is provided. |
| `config` | `str`, `Path`, `dict`, or `None` | `None` | Config file path or dict for overrides. Ignored if `model` is provided. |
| `device` | `str` | `"cuda"` | `"cuda"` or `"cpu"`. Ignored if `model` is provided. |
| `batch_size` | `int` | `4` | Images per forward pass (for directory/file inputs) |
| `threshold` | `float` | `0.3` | Highlight detection threshold (0.0–1.0) |
| `dilation` | `int` | `40` | Highlight mask dilation in pixels |
| `resize_output` | `bool` | `True` | Resize output to original input size |
| `verbose` | `bool` | `False` | Print progress |
| `model` | `UnReflectModel` or `None` | `None` | Pre-loaded model instance. If provided, skips model loading. |

**Returns:** If `output` is `None`, a tensor of shape `[B, 3, H, W]`; otherwise `None` (results written to disk).

**Example (API):**

```python
from unreflectanything import inference
import torch

inference("input.png", output="output.png")
inference("input_dir/", output="output_dir/", batch_size=8, threshold=0.5)
img = torch.rand(1, 3, 448, 448)
result = inference(img)  # returns tensor
```

---

## Command-line interface

**API equivalent:** The same behavior is available in Python with [`inference()`](#python-api); see that section for the corresponding parameters.

```bash
unreflect inference [OPTIONS] INPUT
```

| Argument | Description |
|----------|-------------|
| `INPUT` | Input image file or directory (required) |

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--output` | `-o` | `./output/` | Output file or directory |
| `--weights` | `-w` | cache dir | Path to model weights |
| `--config` | `-c` | — | Inference config YAML |
| `--device` | `-d` | `cuda` | `cuda` or `cpu` |
| `--batch-size` | `-b` | `4` | Batch size |
| `--threshold` | — | `0.3` | Highlight detection threshold |
| `--dilation` | — | `40` | Highlight mask dilation |
| `--no-resize` | — | — | Do not resize output to original size |
| `--verbose` | `-v` | — | Verbose output |

**Example (CLI):**

```bash
unreflect inference input.png -o output.png
unreflect inference ./images/ -o ./outputs/ -b 8
unreflect inference input.png -o output.png -w /path/to/weights.pt -d cpu -v
```

---

## Model API

For repeated inference on batched tensors without reloading the model each time, use the **model factory** and **UnReflectModel** wrapper. This gives you a single `torch.nn.Module` that you load once and call with `[B, 3, H, W]` RGB tensors.

### `model()`

```python
def model(
    pretrained: bool = True,
    weights_path: Optional[Union[str, Path]] = None,
    device: str = "cuda",
    config_path: Optional[Union[str, Path]] = None,
    verbose: bool = False,
    config: Optional[Union[dict, Any]] = None,
    weights: Optional[Union[str, Path, dict, Any]] = None,
    strict: bool = True,
) -> UnReflectModel
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `pretrained` | `bool` | `True` | If `True`, load checkpoint weights. If `False`, build architecture only. |
| `weights_path` | `str`, `Path`, or `None` | `None` | Path to checkpoint (default: cache dir). |
| `device` | `str` | `"cuda"` | Device to load the model on. |
| `config_path` | `str`, `Path`, or `None` | `None` | Path to YAML config. |
| `verbose` | `bool` | `False` | Print progress messages. |
| `config` | `dict` or `None` | `None` | In-memory config object (overrides `config_path`). |
| `weights` | `dict` or `None` | `None` | In-memory state dict (overrides `weights_path`). |
| `strict` | `bool` | `True` | Strict state dict loading. |

**Returns:** An `UnReflectModel` instance.

**Example:**

```python
import unreflectanything as ura

# Get a pretrained instance (run 'ura download --weights' first)
uramodel = ura.model(pretrained=True)
images = torch.rand(2, 3, 448, 448, device="cuda")  # [B, 3, H, W]
diffuse = uramodel(images)  # [B, 3, H, W]
```

### `UnReflectModel`

`UnReflectModel` is a `torch.nn.Module` wrapper returned by `ura.model()`.

**Attributes:**

| Attribute | Description |
|-----------|-------------|
| `image_size` | Expected spatial size (side) for the encoder (e.g. 448) |
| `device` | Device the model lives on |

**`forward()` / call signature:**

```python
def forward(
    self,
    images: Tensor,                    # [B, 3, H, W], values in [0, 1]
    threshold: float = 0.3,
    dilation: int = 40,
    inpaint_mask_override: Optional[Tensor] = None,  # [B, 1, H, W] optional mask
    return_dict: bool = False,
) -> Union[Tensor, Dict[str, Tensor]]
```

| Parameter | Description |
|-----------|-------------|
| `images` | Batched RGB tensor `[B, 3, H, W]` in [0, 1]; moved to model device automatically |
| `threshold` | Highlight detection threshold (default: 0.3) |
| `dilation` | Highlight mask dilation in pixels (default: 40) |
| `inpaint_mask_override` | Optional mask to force inpainting regions (1 = inpaint); if `None`, model uses its highlight head |
| `return_dict` | If `True`, return full output dict (`diffuse`, `highlight`, etc.); if `False`, return only the diffuse tensor |

**Returns:** If `return_dict=False`, a tensor of shape `[B, 3, H, W]`. If `return_dict=True`, a dict with at least `diffuse`, `highlight` keys.

**Example:**

```python
uramodel = ura.model(pretrained=True)
uramodel.eval()
diffuse = uramodel(images, threshold=0.4, dilation=20)
# Full outputs
outputs = uramodel(images, return_dict=True)
highlight_mask = outputs["highlight"]
```
