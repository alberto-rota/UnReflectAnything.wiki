# `unreflectanything cache`

Manage the local asset cache: print the cache directory (where weights, images, notebooks, and configs are stored) or clear cached assets. The cache root is platform-specific (`~/.cache/unreflectanything` on Linux/macOS, or `%LOCALAPPDATA%\unreflectanything` on Windows; overridable via `$XDG_CACHE_HOME` on Unix).

---

## Python API

**CLI equivalent:** Use [`unreflect cache --dir`](#command-line-interface) to print the cache path, or `unreflect cache --clear` to clear it.

```python
def cache(asset_name: Optional[str] = None) -> Path
def cache_clear(asset_name: Optional[str] = None) -> Path
```

| Function | Description |
|----------|-------------|
| `cache(asset_name=None)` | Return the cache directory. `None` or omitted = base dir; use `"weights"`, `"images"`, `"notebooks"`, or `"configs"` for a subdir. |
| `cache_clear(asset_name=None)` | Delete the cache (or only the given subdir). `None` = entire cache tree. |

**Returns:** `cache()` returns a `Path`. `cache_clear()` removes the directory and prints a confirmation.

**Example (API):**

```python
from unreflectanything import cache, cache_clear

base = cache()                    # ~/.cache/unreflectanything
weights_dir = cache("weights")    # base / "weights"
cache_clear("weights")            # delete only weights subdir
cache_clear()                     # delete entire cache
```

**Backward compatibility:** `cache_dir(subdir)` is an alias for `cache(subdir)` and is still supported. The legacy `get_cache_dir(subdir)` is also available.

---

## Command-line interface

**API equivalent:** The same behavior is available in Python with [`cache()`](#python-api) and [`cache_clear()`](#python-api).

```bash
unreflect cache (--dir | --clear) [--weights | --images | --notebooks | --configs]
```

At least one of `--dir` or `--clear` is required.

| Option | Description |
|--------|-------------|
| `--dir` | Print the cache directory (base or the selected subdir). |
| `--clear` | Delete cached assets (entire cache or the selected subdir). |
| `--weights` | Limit to weights cache subdir (with `--dir` or `--clear`). |
| `--images` | Limit to sample images cache subdir. |
| `--notebooks` | Limit to notebooks cache subdir. |
| `--configs` | Limit to configs cache subdir. |

**Example (CLI):**

```bash
unreflect cache --dir
unreflect cache --dir --weights
unreflect cache --clear --weights
unreflect cache --clear
```
