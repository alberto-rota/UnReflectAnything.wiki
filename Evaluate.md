# `unreflectanything evalutate`

Compute image quality metrics between model output and reference (ground truth) images. Supports single images, directories, or (API only) tensors. Optional mask for masked evaluation.

---

## Python API

**CLI equivalent:** The same behavior is available from the shell with [`unreflect evaluate`](#command-line-interface); positional arguments and `--metrics` / `--mask` map to the parameters below.

```python
def evaluate(
    output: Union[str, Path, Tensor],
    reference: Union[str, Path, Tensor],
    metrics: Optional[List[str]] = None,
    mask: Optional[Union[str, Path, Tensor]] = None,
) -> Dict[str, float]
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `output` | `str`, `Path`, or `Tensor` | required | Model output: file, directory, or tensor `[B, C, H, W]` |
| `reference` | `str`, `Path`, or `Tensor` | required | Reference images (same format as output) |
| `metrics` | `List[str]` or `None` | `None` | Metrics to compute; `None` = all |
| `mask` | `str`, `Path`, `Tensor`, or `None` | `None` | Optional mask for masked evaluation |

**Available metrics:**

| Metric | Description | Prefer |
|--------|-------------|--------|
| `psnr` | Peak Signal-to-Noise Ratio (dB) | higher |
| `ssim` | Structural Similarity Index | higher |
| `mse` | Mean Squared Error | lower |
| `deltaE2000` | Color difference (LAB) | lower |
| `gmsd` | Gradient Magnitude Similarity Deviation | lower |
| `dists` | Deep Image Structure and Texture Similarity | lower |

**Returns:** `Dict[str, float]` — metric names to values.

**Example (API):**

```python
from unreflectanything import evaluate
import torch

evaluate("output.png", "reference.png")
evaluate("outputs/", "references/")
evaluate("output.png", "reference.png", metrics=["psnr", "ssim", "deltaE2000"])
evaluate("output.png", "reference.png", mask="highlight_mask.png")
pred = torch.rand(4, 3, 256, 256)
gt = torch.rand(4, 3, 256, 256)
evaluate(pred, gt)
```

---

## Command-line interface

**API equivalent:** The same behavior is available in Python with [`evaluate()`](#python-api); see that section for parameters and available metrics.

```bash
unreflect evaluate OUTPUT REFERENCE [OPTIONS]
```

| Argument | Description |
|----------|-------------|
| `OUTPUT` | Output image or directory (required) |
| `REFERENCE` | Reference image or directory (required) |

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--metrics` | `-m` | all | Comma-separated: `psnr,ssim,mse,deltaE2000,gmsd,dists` |
| `--all` | `-a` | — | Compute all metrics |
| `--mask` | — | — | Mask for masked evaluation |
| `--output-file` | `-o` | — | Save results to JSON file |

**Example (CLI):**

```bash
unreflect evaluate output.png reference.png
unreflect evaluate outputs/ references/
unreflect evaluate output.png reference.png -m psnr,ssim,deltaE2000
unreflect evaluate output.png reference.png -a -o results.json
unreflect evaluate output.png reference.png --mask mask.png
```
