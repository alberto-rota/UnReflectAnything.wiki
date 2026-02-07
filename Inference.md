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
    brightness_threshold: float = 0.8,
    resize_output: bool = True,
    verbose: bool = False,
) -> Optional[Tensor]
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `input` | `str`, `Path`, or `Tensor` | required | Image file, directory, or tensor `[B, 3, H, W]` in [0, 1] |
| `output` | `str`, `Path`, or `None` | `None` | If set, results are saved here; if `None`, returns a tensor |
| `weights_path` | `str`, `Path`, or `None` | `None` | Model weights path (default: cache dir) |
| `config` | `str`, `Path`, `dict`, or `None` | `None` | Config file path or dict for overrides |
| `device` | `str` | `"cuda"` | `"cuda"` or `"cpu"` |
| `batch_size` | `int` | `4` | Images per forward pass |
| `brightness_threshold` | `float` | `0.8` | Highlight detection threshold (0.0–1.0) |
| `resize_output` | `bool` | `True` | Resize output to original input size |
| `verbose` | `bool` | `False` | Print progress |

**Returns:** If `output` is `None`, a tensor of shape `[B, 3, H, W]`; otherwise `None` (results written to disk).

**Example (API):**

```python
from unreflectanything import inference
import torch

inference("input.png", output="output.png")
inference("input_dir/", output="output_dir/", batch_size=8)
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
| `--brightness-threshold` | — | `0.8` | Highlight detection threshold |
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
    pretrained: bool = False,
    weights_path: Optional[Union[str, Path]] = None,
    device: str = "cuda",
    config: Optional[Union[str, Path, dict]] = None,
    inpaint_mask_dilation: int = 11,
) -> model class or UnReflectModel
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `pretrained` | `bool` | `False` | If `False`, return the model class; if `True`, return a loaded `UnReflectModel` instance |
| `weights_path` | `str`, `Path`, or `None` | `None` | Path to checkpoint (default: cache dir); only used when `pretrained=True` |
| `device` | `str` | `"cuda"` | Device to load the model on when `pretrained=True` |
| `config` | `str`, `Path`, `dict`, or `None` | `None` | Config source for architecture when loading checkpoint |
| `inpaint_mask_dilation` | `int` | `11` | Dilation for the inpainting mask; only used when `pretrained=True` |

**Returns:** If `pretrained=False`, the model class (`UnReflect_Model_TokenInpainter`). If `pretrained=True`, an `UnReflectModel` instance (see below).

**Example:**

```python
import unreflectanything as ura

# Get the class (e.g. for training or custom config)
ModelClass = ura.model()

# Get a pretrained instance (run 'ura download --weights' first)
uramodel = ura.model(pretrained=True)
images = torch.rand(2, 3, 448, 448, device="cuda")  # [B, 3, H, W]
diffuse = uramodel(images)  # [B, 3, H, W]
```

### `UnReflectModel`

`UnReflectModel` is a `torch.nn.Module` wrapper returned by `ura.model(pretrained=True)`. You do not construct it directly with `pretrained=False`; use `ura.model()` to get the raw class instead.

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
    inpaint_mask_dilation: Optional[int] = None,
    inpaint_mask_override: Optional[Tensor] = None,  # [B, 1, H, W] optional mask
    return_dict: bool = False,
) -> Union[Tensor, Dict[str, Tensor]]
```

| Parameter | Description |
|-----------|-------------|
| `images` | Batched RGB tensor `[B, 3, H, W]` in [0, 1]; moved to model device automatically |
| `inpaint_mask_dilation` | Override dilation for this call (default: value from constructor) |
| `inpaint_mask_override` | Optional mask to force inpainting regions (1 = inpaint); if `None`, model uses its highlight head |
| `return_dict` | If `True`, return full output dict (`diffuse`, `highlight`, `patch_mask`, etc.); if `False`, return only the diffuse tensor |

**Returns:** If `return_dict=False`, a tensor of shape `[B, 3, H, W]`. If `return_dict=True`, a dict with at least `diffuse`, `highlight`, and other keys.

**Example:**

```python
uramodel = ura.model(pretrained=True)
uramodel.eval()
diffuse = uramodel(images)
# Full outputs
outputs = uramodel(images, return_dict=True)
highlight_mask = outputs["highlight"]
```
