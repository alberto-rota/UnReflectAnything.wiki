UnReflectAnything is a deep learning method for removing specular reflections from RGB images. This wiki documents the **Python API** and **command-line interface (CLI)**. Both use the same implementation, so behavior is identical whether you call the library from code or run commands in a terminal.

---

## Overview

| Capability | API | CLI |
|------------|-----|-----|
| Run model on images | [`inference()`](Inference#python-api) | [`unreflect inference`](Inference#command-line-interface) |
| Train the model | [`train()`](Train#python-api) | [`unreflect train`](Train#command-line-interface) |
| Test a trained model | [`test()`](Test#python-api) | [`unreflect test`](Test#command-line-interface) |
| Download weights, images, notebooks | [`download()`](Download#python-api) | [`unreflect download`](Download#command-line-interface) |
| Compute evaluation metrics | [`evaluate()`](Evaluate#python-api) | [`unreflect evaluate`](Evaluate#command-line-interface) |
| Verify dataset structure | [`verify_dataset()`](Verify-dataset#python-api) | [`unreflect dataset verify`](Verify-dataset#command-line-interface) |
| Get citation text | [`cite()`](Cite#python-api) | [`unreflect cite`](Cite#command-line-interface) |

Each command page below describes both the API and the CLI for that feature, with cross-references between the two.

---

## Getting started

1. [Installation](Installation) — install the package and optional dependencies.
2. Choose a command from the sidebar (e.g. [Inference](Inference)) to see parameters, options, and examples for both API and CLI.
3. [Examples](Examples) — end-to-end workflows in Python and shell.

---

## Entry points

- **CLI:** Use `unreflectanything`, `unreflect`, or `ura` (they are equivalent). Example: `unreflect inference input.png -o output.png  `
- **API:** Import from the `unreflectanything` package. Example: `from unreflectanything import inference; inference("input.png", output="output.png")`

# Installation

Install the package from PyPI:

```bash
pip install unreflectanything
```

For GPU support, install PyTorch with the appropriate CUDA version for your system (see [PyTorch Get Started](https://pytorch.org/get-started/locally/)).

To use the [download](Download) command (weights, sample images, notebooks) from the Hugging Face Hub, install the optional dependency:

```bash
pip install unreflectanything[weights]
```

After installation, the CLI is available as `unreflect`, `unreflectanything`, or `ura`. Check that it works:

```bash
unreflect --help
```

# Python API overview

All API functions live in the `unreflectanything` package. Each command is documented on its own page with signature, parameters, return value, and examples. The table below links to the **API section** of each command; the same pages also document the corresponding CLI.

```python
from unreflectanything import inference, train, test, download, evaluate, verify_dataset, cite
```

| Function | Description | Full reference |
|----------|-------------|-----------------|
| `inference()` | Run model on images; file or tensor in, file or tensor out | [Inference — Python API](Inference#python-api) |
| `train()` | Run training pipeline | [Train — Python API](Train#python-api) |
| `test()` | Run test pipeline on a trained model | [Test — Python API](Test#python-api) |
| `download()` | Download weights, images, or notebooks | [Download — Python API](Download#python-api) |
| `evaluate()` | Compute metrics between output and reference | [Evaluate — Python API](Evaluate#python-api) |
| `verify_dataset()` | Check dataset structure | [Verify dataset — Python API](Verify-dataset#python-api) |
| `cite()` | Get citation in chosen format | [Cite — Python API](Cite#python-api) |

For CLI usage, see [CLI overview](CLI) or the "Command-line interface" section on each command page.


# Command-line interface overview

The CLI is available as `unreflectanything`, `unreflect`, or `ura`. Each command is documented on its own page with usage, options, and examples. The table below links to the **CLI section** of each command; the same pages also document the corresponding API.

```bash
unreflect --help
```

| Command | Description | Full reference |
|---------|-------------|-----------------|
| `unreflect inference INPUT` | Run model on image(s) | [Inference — CLI](Inference#command-line-interface) |
| `unreflect train` | Run training pipeline | [Train — CLI](Train#command-line-interface) |
| `unreflect test` | Run test pipeline | [Test — CLI](Test#command-line-interface) |
| `unreflect download` | Download weights, images, or notebooks | [Download — CLI](Download#command-line-interface) |
| `unreflect evaluate OUTPUT REFERENCE` | Compute metrics | [Evaluate — CLI](Evaluate#command-line-interface) |
| `unreflect dataset verify PATH` | Check dataset structure | [Verify dataset — CLI](Verify-dataset#command-line-interface) |
| `unreflect cite` | Print citation | [Cite — CLI](Cite#command-line-interface) |

For API usage, see [API overview](API) or the "Python API" section on each command page.
