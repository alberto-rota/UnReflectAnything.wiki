# `unreflectanything test`

Run the test or evaluation pipeline on a trained model. The run (checkpoint) to evaluate is specified in the config or via overrides.

---

## Python API

**CLI equivalent:** The same behavior is available from the shell with [`unreflect test`](#command-line-interface); see that section for the corresponding options.

```python
def test(
    config: Union[str, Path] = "config_test.yaml",
    **overrides,
) -> None
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `config` | `str` or `Path` | `"config_test.yaml"` | Path to test config YAML |
| `**overrides` | keyword args | — | Config overrides as `PARAM=value` |

**Returns:** `None`

**Example (API):**

```python
from unreflectanything import test

test()
test(RUN="gallant-bush-806")
test(config="configs/test_config.yaml", RUN="my-run-name", BATCH_SIZE=16)
```

---

## Command-line interface

**API equivalent:** The same behavior is available in Python with [`test()`](#python-api); see that section for the corresponding parameters.

```bash
unreflect test [OPTIONS] [PASSTHROUGH...]
```

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--config` | `-c` | `config_test.yaml` | Test config YAML |

Passthrough: `--PARAM=value` overrides config parameters (e.g. `--RUN=gallant-bush-806`).

**Example (CLI):**

```bash
unreflect test
unreflect test --RUN=gallant-bush-806
unreflect test -c configs/test_config.yaml
```
