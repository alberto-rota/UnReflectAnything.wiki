# `unreflectanything cite`

Return the citation for UnReflectAnything in a chosen format (BibTeX, APA, MLA, IEEE, or plain text). Useful for papers and references.

---

## Python API

**CLI equivalent:** The same behavior is available from the shell with [`unreflect cite`](#command-line-interface); the format is selected by the corresponding option flags.

```python
def cite(
    format: Literal["bibtex", "apa", "mla", "ieee", "plain"] = "bibtex"
) -> str
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `format` | `"bibtex"`, `"apa"`, `"mla"`, `"ieee"`, `"plain"` | `"bibtex"` | Citation format |

**Returns:** `str` — citation text.

**Example (API):**

```python
from unreflectanything import cite

cite()
cite("apa")
cite("ieee")
```

---

## Command-line interface

**API equivalent:** The same behavior is available in Python with [`cite()`](#python-api); the format is chosen by the option below.

```bash
unreflect cite [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--bibtex` | BibTeX (default) |
| `--apa` | APA format |
| `--mla` | MLA format |
| `--ieee` | IEEE format |
| `--plain` | Plain text |

**Example (CLI):**

```bash
unreflect cite
unreflect cite --apa
unreflect cite --ieee
unreflect cite --bibtex | pbcopy
```
