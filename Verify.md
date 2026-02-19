# `unreflectanything verify`

The `verify` callable checks either **dataset structure** or **weights integrity**. Specify which to run with the API argument `what` or the CLI flags `--dataset` / `--weights`.

---

## Modes

| Mode | API | CLI | Description |
|------|-----|-----|-------------|
| Dataset | `verify("dataset", path=...)` | `unreflect verify --dataset --path PATH` | Checks that the directory has the expected structure for the given dataset type (or auto-detects). |
| Weights | `verify("weights", weights_path=...)` | `unreflect verify --weights` | Checks that the weights file exists and loads into the model with no state_dict key alignment errors (no missing or unexpected keys). |

---

## Python API

**CLI equivalent:** The same behavior is available from the shell with [`unreflect verify`](#command-line-interface); use `--dataset` / `--path` or `--weights` / `--weights-path` to match the parameters below.

```python
def verify(
    what: Literal["dataset", "weights"],
    path: Optional[Union[str, Path]] = None,
    weights_path: Optional[Union[str, Path]] = None,
    dataset_type: Optional[str] = None,
    config: Optional[Union[str, Path]] = None,
    model_config_path: Optional[Union[str, Path]] = None,
) -> bool
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `what` | `"dataset"` or `"weights"` | required | Which verification to run. |
| `path` | `str`, `Path`, or `None` | `None` | Dataset root directory (required when `what="dataset"`). |
| `weights_path` | `str`, `Path`, or `None` | `None` | Weights file path (optional when `what="weights"`; default: cache). |
| `dataset_type` | `str` or `None` | `None` | Dataset type: `SCRREAM`, `HOUSECAT6D`, `POLARGB`, `RGBP`; `None` = auto-detect (dataset only). |
| `config` | `str`, `Path`, or `None` | `None` | Config file for dataset verification (dataset only). |
| `model_config_path` | `str`, `Path`, or `None` | `None` | Model config YAML for weights verification if the checkpoint has no embedded config (weights only). |

**Returns:** `True` if verification passed, `False` otherwise.

**Example (API):**

```python
from unreflectanything import verify

# Verify dataset structure
verify("dataset", path="/data/my_dataset")
verify("dataset", path="/data/SCRREAM", dataset_type="SCRREAM")

# Verify weights (default cache location)
verify("weights")

# Verify weights at a custom path
verify("weights", weights_path="/path/to/weights.pt")
verify("weights", weights_path="/path/to/weights.pt", model_config_path="config/train.yaml")
```

**Backward compatibility:** `verify_dataset(path, dataset_type=..., config=...)` is equivalent to `verify(what="dataset", path=path, ...)` and remains available.

---

## Command-line interface

**API equivalent:** The same behavior is available in Python with [`verify()`](#python-api); use `what`, `path`, and `weights_path` as above.

```bash
unreflect verify [OPTIONS]
```

You must specify exactly one of `--dataset` or `--weights`.

| Option | Short | Description |
|--------|-------|-------------|
| `--dataset` | — | Verify dataset structure; requires `--path`. |
| `--weights` | — | Verify weights file exists and loads into model with no key alignment errors. |
| `--path` | `-p` | Dataset root directory (required when `--dataset`). |
| `--weights-path` | `-w` | Path to weights file (optional when `--weights`; default: cache). |
| `--type` | `-t` | Dataset type: `SCRREAM`, `HOUSECAT6D`, `POLARGB`, etc. (only with `--dataset`). |
| `--config` | `-c` | Config file for dataset verification (only with `--dataset`). |
| `--model-config` | `-m` | Model config YAML for weights verification (only with `--weights`). |

**Exit codes:** `0` = verification passed, `1` = verification failed or invalid arguments.

**Example (CLI):**

```bash
# Dataset verification
unreflect verify --dataset --path /data/my_dataset
unreflect verify --dataset -p /data/SCRREAM -t SCRREAM
unreflect verify --dataset --path /data/ds -c config.yaml

# Weights verification
unreflect verify --weights
unreflect verify --weights -w /path/to/weights.pt
unreflect verify --weights --model-config config/train.yaml

# In scripts
if unreflect verify --dataset --path /data/dataset; then echo "Dataset valid"; fi
if unreflect verify --weights; then echo "Weights OK"; fi
```
