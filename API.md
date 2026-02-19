# UnReflectAnything API Reference

This document describes the public Python API and CLI subcommands. The package is organized so that each subcommand is implemented in a single module and is callable both from the CLI and from Python.

## Inference and model loading

### Recommended: `model(pretrained=True)`

Load a pretrained model for inference (tensor-in, tensor-out):

```python
import unreflectanything as ura
model = ura.model(pretrained=True)  # uses cache weights and default config
# Optional: ura.model(pretrained=True, weights_path="...", config_path="...", device="cuda")
images = torch.rand(2, 3, 448, 448, device="cuda")  # [B, 3, H, W]
diffuse = model(images)  # [B, 3, H, W]
```

### Advanced: `load_pretrained` (inference module)

For direct access to the raw loaded module (e.g. when not using the `UnReflectModel` wrapper), use `load_pretrained` from the root `inference` module:

```python
from inference import load_pretrained
model = load_pretrained(
    weights_path="path/to/full_model_weights.pt",
    config=None,  # or path/dict; resolved from checkpoint if None
    device="cuda",
    strict=False,
    verbose=False,
    default_config_path=None,  # optional fallback config path
)
```

Config is resolved in order: checkpoint, run directory (if `run`/`runs_dir` set), `config` argument, `default_config_path`.

### `inference(input, output=None, ...)`

Run inference on an image file, directory, or tensor. Saves to disk if `output` is set; otherwise returns a tensor.

- **input**: Path to image/directory or tensor `[B, 3, H, W]`
- **output**: Optional output file/directory. If `None`, returns tensor.
- **weights_path**, **config**, **device**, **batch_size**, **threshold**, **dilation**, **resize_output**, **verbose**

---

## Training and testing

### `train(config, resume_run=None, boot=False, **overrides)`

Run the training pipeline. Uses `main.run_pipeline(mode="train")` with the given config path and overrides (e.g. `EPOCHS=50`).

### `test(config, **overrides)`

Run the test/evaluation pipeline. Uses `main.run_pipeline(mode="test")` with the given config.

---

## Download

### `download(what=None, *, asset=None, output_dir=None, variant="default", force=False)`

Download assets from the HuggingFace repository. `what` / `asset`: `"weights"`, `"images"`, `"notebooks"`, `"configs"`, or `"all"`. Returns the path to the directory where files were saved.

---

## Evaluate

### `evaluate(output, reference, metrics=None, mask=None)`

Compute image quality metrics between output and reference (paths or tensors). `metrics`: list of names (e.g. `["psnr", "ssim"]`) or `None` for all. Returns a dict of metric names to values.

---

## Verify

### `verify(what, path=None, weights_path=None, dataset_type=None, config=None, model_config_path=None)`

- **what**: `"dataset"` or `"weights"`
- **dataset**: Requires `path`; checks directory structure (optional `dataset_type`, `config`).
- **weights**: Checks that the weights file exists and loads with no key errors (optional `weights_path`, `model_config_path`).

### `verify_dataset(path, dataset_type=None, config=None)`

Convenience wrapper for `verify(what="dataset", path=path, ...)`.

---

## Citation and utilities

### `cite(format="bibtex")`

Return the project citation. `format`: `"bibtex"`, `"apa"`, `"mla"`, `"ieee"`, or `"plain"`.

### `cache(asset_name=None)`, `cache_clear(asset_name=None)`

- **cache(asset_name=None)**: Return the cache directory. `None` = base dir; use `"weights"`, `"images"`, `"notebooks"`, or `"configs"` for a subdir. See [Cache](Cache#python-api).
- **cache_clear(asset_name=None)**: Delete the cache (or only the given subdir). `None` = entire cache.

**Legacy:** `get_cache_dir(subdir="")` and `cache_dir(subdir)` are still supported; prefer `cache()`.

### `ImageDirDataset`, `DEFAULT_IMAGE_EXTENSIONS`

- **ImageDirDataset**: `torch.utils.data.Dataset` that reads images from a directory; supports `target_size`, `return_path`, and `extensions`.
- **DEFAULT_IMAGE_EXTENSIONS**: Tuple of default image file extensions (e.g. `.png`, `.jpg`).

---

## Legacy API (still supported)

- **run_pipeline**: Train or test via `main.run_pipeline(mode="train"|"test")`.
- **run_inference**: Run inference from `InferenceOptions` (root `inference` module).
- **InferenceOptions**: Dataclass for inference configuration.
- **compute_highlight_mask**: Compute binary highlight masks from RGB batch (root `inference` module).
