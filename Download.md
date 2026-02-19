# `unreflectanything download`

Download assets from the Hugging Face repository: pretrained weights (`weights/`), sample images (`sample_images/`), example notebooks (`notebooks/`), or YAML configs (`configs/`). Requires the optional dependency `unreflectanything[weights]` (see [Installation](Installation)).

---

## Python API

**CLI equivalent:** The same behavior is available from the shell with [`unreflect download`](#command-line-interface); use the flags `--weights`, `--images`, `--notebooks`, `--configs`, or `--all` to match the `what` / `asset` argument.

```python
def download(
    what: Optional[Literal["weights", "images", "notebooks", "configs", "all"]] = None,
    *,
    asset: Optional[Literal["weights", "images", "notebooks", "configs", "all"]] = None,
    output_dir: Optional[Union[str, Path]] = None,
    variant: str = "default",
    force: bool = False,
) -> Path
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `what` | `"weights"`, `"images"`, `"notebooks"`, `"configs"`, `"all"` | `None` | Asset type to download (positional) |
| `asset` | `"weights"`, `"images"`, `"notebooks"`, `"configs"`, `"all"` | `None` | Alias for `what` (e.g. `download(asset="weights")`) |
| `output_dir` | `str`, `Path`, or `None` | `None` | Output directory (default: cache) |
| `variant` | `str` | `"default"` | Weights variant when downloading weights |
| `force` | `bool` | `False` | Re-download even if files exist |

If neither `what` nor `asset` is given, defaults to `"weights"`.

**Returns:** `Path` — directory where files were saved.

**Cache directory:** To get the base cache directory (e.g. `~/.cache/unreflectanything`) or a specific subdir in code, use:

```python
from unreflectanything import cache

base = cache()              # e.g. ~/.cache/unreflectanything
weights_dir = cache("weights")   # base / "weights"
# Assets are under base/weights, base/images, base/notebooks, base/configs
```

**Example (API):**

```python
from unreflectanything import download

download("weights")
download(asset="weights")
download(asset="images")
download(asset="notebooks")
download(asset="configs")
download("all")
download("weights", output_dir="./my_weights/", force=True)
```

---

## Command-line interface

**API equivalent:** The same behavior is available in Python with [`download()`](#python-api); the `what` argument corresponds to the flags below.

```bash
unreflect download [OPTIONS]
```

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--weights` | — | — | Download pretrained weights |
| `--images` | — | — | Download sample images |
| `--notebooks` | — | — | Download example notebooks |
| `--configs` | — | — | Download YAML configs (training, inference, etc.) |
| `--all` | — | — | Download everything |
| `--output-dir` | `-o` | cache dir | Output directory |
| `--variant` | — | `default` | Weights variant |
| `--force` | `-f` | — | Force re-download |

Specify at least one of `--weights`, `--images`, `--notebooks`, `--configs`, or `--all`. If none is given, the CLI typically defaults to weights.

**Cache directory:** To print the cache path from the shell, use `unreflect cache --dir` (optionally with `--weights`, `--images`, `--notebooks`, or `--configs` to print that subdir). To clear cached assets, use `unreflect cache --clear` (optionally with the same subdir flags).

**Example (CLI):**

```bash
unreflect download --weights
unreflect download --images
unreflect download --notebooks
unreflect download --configs
unreflect download --all
unreflect download --weights -o ./my_weights/ -f

# Print cache directory (base or a subdir)
unreflect cache --dir
unreflect cache --dir --weights

# Clear cache (entire or a subdir)
unreflect cache --clear
unreflect cache --clear --weights
```
