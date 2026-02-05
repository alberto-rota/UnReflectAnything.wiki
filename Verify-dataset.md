# `unreflectanything dataset verify`

Check that a dataset directory has the expected structure for training or testing. You can specify the dataset type or let the tool try to detect it.

---

## Python API

**CLI equivalent:** The same behavior is available from the shell with [`unreflect dataset verify`](#command-line-interface); the positional path and options map to the parameters below.

```python
def verify_dataset(
    path: Union[str, Path],
    dataset_type: Optional[str] = None,
    config: Optional[Union[str, Path]] = None,
) -> bool
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `path` | `str` or `Path` | required | Dataset root directory |
| `dataset_type` | `str` or `None` | `None` | One of `SCRREAM`, `HOUSECAT6D`, `POLARGB`, `RGBP`; `None` = auto-detect |
| `config` | `str`, `Path`, or `None` | `None` | Config file with dataset specs |

**Returns:** `True` if the dataset is valid, `False` otherwise.

**Example (API):**

```python
from unreflectanything import verify_dataset

verify_dataset("/data/my_dataset")
verify_dataset("/data/SCRREAM", dataset_type="SCRREAM")
```

---

## Command-line interface

**API equivalent:** The same behavior is available in Python with [`verify_dataset()`](#python-api); see that section for parameters and return value.

```bash
unreflect dataset verify PATH [OPTIONS]
```

| Argument | Description |
|----------|-------------|
| `PATH` | Dataset root directory (required) |

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--type` | `-t` | auto-detect | Dataset type: `SCRREAM`, `HOUSECAT6D`, `POLARGB`, etc. |
| `--config` | `-c` | — | Config file with dataset specs |

**Exit codes:** `0` = valid, `1` = invalid.

**Example (CLI):**

```bash
unreflect dataset verify /data/my_dataset
unreflect dataset verify /data/SCRREAM -t SCRREAM
if unreflect dataset verify /data/dataset; then echo "Valid"; fi
```
