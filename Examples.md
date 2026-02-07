End-to-end workflows using the API and CLI. Each command used here is documented on its own page (see sidebar) with full parameters and options.

---

## Python: full workflow

Download weights, run inference on a directory, then evaluate against ground truth:

```python
from unreflectanything import download, inference, evaluate

download("weights")
inference(
    input="my_images/",
    output="results/",
    batch_size=8,
    verbose=True,
)
metrics = evaluate(
    output="results/",
    reference="ground_truth/",
    metrics=["psnr", "ssim", "deltaE2000"],
)
print(f"PSNR: {metrics['psnr']:.2f} dB")
print(f"SSIM: {metrics['ssim']:.4f}")
print(f"Delta E 2000: {metrics['deltaE2000']:.2f}")
```

---

## Python: tensor-based inference

Run inference on in-memory tensors (no file I/O) and get a tensor back:

```python
import torch
from unreflectanything import inference

images = torch.rand(16, 3, 448, 448)  # [B, C, H, W]
results = inference(images)  # [16, 3, 448, 448]
```

---

## Python: model factory and UnReflectModel

Load a pretrained model once and call it repeatedly on batched RGB tensors. Use `ura.model(pretrained=True)` to get an `UnReflectModel` instance (a `torch.nn.Module`); then call it with `[B, 3, H, W]` tensors. This avoids reloading weights on every batch.

```python
import torch
import unreflectanything as ura

# One-time load (requires 'ura download --weights')
uramodel = ura.model(pretrained=True)
uramodel.eval()

# Batched inference
images = torch.rand(4, 3, 448, 448, device=uramodel.device)  # [B, 3, H, W]
diffuse = uramodel(images)  # [B, 3, H, W]

# Optional: full output dict (highlight mask, etc.)
outputs = uramodel(images, return_dict=True)
```

To get only the model class (e.g. for training or custom config), use `ura.model()` with no arguments.

---

## Shell: pipeline

Equivalent workflow from the command line:

```bash
unreflect download --weights
unreflect inference ./my_images/ -o ./results/ -b 8 -v
unreflect evaluate ./results/ ./ground_truth/ -a -o metrics.json
unreflect cite --bibtex >> references.bib
```

---

## Cross-reference

- [Inference](Inference) — API and CLI for running the model
- [Train](Train) — API and CLI for training
- [Evaluate](Evaluate) — API and CLI for metrics
- [Download](Download) — API and CLI for assets
