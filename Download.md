# `unreflectanything download`

Download assets from the Hugging Face repository: pretrained weights, sample images, or example notebooks. Requires the optional dependency `unreflectanything[weights]` (see [Installation](Installation)).

---

## Python API

**CLI equivalent:** The same behavior is available from the shell with [`unreflect download`](#command-line-interface); use the flags `--weights`, `--images`, `--notebooks`, or `--all` to match the `what` argument.

```python
def download(
    what: Literal["weights", "images", "notebooks", "all"],
    output_dir: Optional[Union[str, Path]] = None,
    variant: str = "default",
    force: bool = False,
) -> Path
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `what` | `"weights"`, `"images"`, `"notebooks"`, `"all"` | required | Asset type to download |
| `output_dir` | `str`, `Path`, or `None` | `None` | Output directory (default: cache) |
| `variant` | `str` | `"default"` | Weights variant when `what="weights"` |
| `force` | `bool` | `False` | Re-download even if files exist |

**Returns:** `Path` — directory where files were saved.

**Example (API):**

```python
from unreflectanything import download

download("weights")
download("images")
download("notebooks")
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
| `--all` | — | — | Download everything |
| `--output-dir` | `-o` | cache dir | Output directory |
| `--variant` | — | `default` | Weights variant |
| `--force` | `-f` | — | Force re-download |

Specify at least one of `--weights`, `--images`, `--notebooks`, or `--all`. If none is given, the CLI typically defaults to weights.

**Example (CLI):**

```bash
unreflect download --weights
unreflect download --images
unreflect download --notebooks
unreflect download --all
unreflect download --weights -o ./my_weights/ -f
```
