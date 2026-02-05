# `unreflectanything train`

Run the training pipeline. Configuration is read from a YAML file; you can resume from a previous run or override parameters.

---

## Python API

**CLI equivalent:** The same behavior is available from the shell with [`unreflect train`](#command-line-interface); see that section for the corresponding options and passthrough arguments.

```python
def train(
    config: Union[str, Path] = "config_train.yaml",
    resume_run: Optional[str] = None,
    boot: bool = False,
    **overrides,
) -> None
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `config` | `str` or `Path` | `"config_train.yaml"` | Path to training config YAML |
| `resume_run` | `str` or `None` | `None` | Run ID to resume (e.g. `"gallant-bush-806"`) |
| `boot` | `bool` | `False` | Boot mode: minimal setup for quick testing |
| `**overrides` | keyword args | — | Config overrides as `PARAM=value` |

**Returns:** `None`

**Example (API):**

```python
from unreflectanything import train

train()
train("configs/my_config.yaml")
train(resume_run="gallant-bush-806")
train(boot=True)
train(config="config_train.yaml", EPOCHS=100, BATCH_SIZE=32, LR=1e-4)
```

---

## Command-line interface

**API equivalent:** The same behavior is available in Python with [`train()`](#python-api); see that section for the corresponding parameters.

```bash
unreflect train [OPTIONS] [PASSTHROUGH...]
```

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--config` | `-c` | `config_train.yaml` | Training config YAML |

Passthrough arguments (mapped to API `resume_run`, `boot`, and `**overrides`):

| Argument | Description |
|----------|-------------|
| `--resume-run RUN` | Resume from existing run |
| `--boot` | Boot mode |
| `--PARAM=value` | Override config parameter |

**Example (CLI):**

```bash
unreflect train
unreflect train -c configs/my_config.yaml
unreflect train --resume-run gallant-bush-806
unreflect train --boot
unreflect train --EPOCHS=100 --BATCH_SIZE=32 --LR=1e-4
```
