UnReflectAnything is a deep learning method for removing specular reflections from RGB images. This wiki documents the **Python API** and **command-line interface (CLI)**. Both use the same implementation, so behavior is identical whether you call the library from code or run commands in a terminal.

---

## Overview

| Capability | API | CLI |
|------------|-----|-----|
| Inference UnReflectAnything | [`inference()`](Inference#python-api) | [`unreflect inference`](Inference#command-line-interface) |
| Model factory (class or pretrained instance) | [`model()`](Inference#model-api), [`[UnReflectModel]`](Inference#model-api) | — |
| Download weights, images, notebooks | [`download()`](Download#python-api) | [`unreflect download`](Download#command-line-interface) |
| Cache directory / clear cache | [`cache()`](Cache#python-api), [`cache_clear()`](Cache#python-api) | [`unreflect cache`](Cache#command-line-interface) |
| Verify dataset or weights | [`verify()`](Verify#python-api) | [`unreflect verify`](Verify#command-line-interface) |
| Get citation text | [`cite()`](Cite#python-api) | [`unreflect cite`](Cite#command-line-interface) |
| Shell completion | — | [`unreflect completion`](Completion) |
| [**WIP**] *Train the model* | [`train()`](Training) | [`unreflect train`](Training) |
| [**WIP**] *Test a trained model* | [`test()`](Test) | [`unreflect test`](Test) |
| [**WIP**] *Compute evaluation metrics* | [`evaluate()`](Evaluate) | [`unreflect evaluate`](Evaluate) |

Each command page below describes both the API and the CLI for that feature, with cross-references between the two.

---

## Getting started

Install the package from PyPI. The most recent release is ![PyPI - Version](https://img.shields.io/pypi/v/unreflectanything?color=3776ab&label=version)

```bash
pip install unreflectanything
```

Minimum requirement is **Python 3.11**, but we encourage installing in an environment with Python>=3.12.
For GPU support, ensure that PyTorch is installed with the appropriate CUDA version for your system (see [PyTorch Get Started](https://pytorch.org/get-started/locally/)).

`pip install unreflectanything` will enable a command line interface and an API with the tools and models for inferencing, training and evaluating the model, but it will not download the pretrained model weights. Download them with the command:

```bash
unreflectanything download --weights
```

Weights are stored by default in `~/.cache/unreflectanything/weights` (or `$XDG_CACHE_HOME/unreflectanything/weights` if set ; `%LOCALAPPDATA%\unreflectanything\weights` for Windows). Use `--output-dir` to choose another location.

Both the weights and images are stored on the [HuggingFace Model Repo](https://huggingface.co/spaces/AlbeRota/UnReflectAnything).

To make sure that weights have been downloaded correctly and that the UnReflectAnything model can load a state dict with no key misalignment error, run:

```bash
unreflectanything verify --weights
```

## Entry points

- **CLI:** Use `unreflectanything`, `unreflect`, or `ura` (they are equivalent). Example: `unreflect inference input.png -o output.png`
- **API:** Import from the `unreflectanything` package. Example: `from unreflectanything import inference; inference("input.png", output="output.png")`


After installation, the CLI is available as `unreflect`, `unreflectanything`, or `ura`. Check that it works:

```bash
unreflect --help
unreflect --version   # or unreflect -v — show installed package version
```

# Python API overview

All API functions live in the `unreflectanything` package. Each command is documented on its own page with signature, parameters, return value, and examples. The table below links to the **API section** of each command; the same pages also document the corresponding CLI.

```python
from unreflectanything import inference, model, train, test, download, cache, cache_clear, evaluate, verify, cite
```

| Function | Description | Full reference |
|----------|-------------|-----------------|
| `inference()` | Run model on images; file or tensor in, file or tensor out | [Inference — Python API](Inference#python-api) |
| `model()` | Return model class or pretrained `UnReflectModel` instance | [Inference — Model API](Inference#model-api) |
| `download()` | Download weights, images, or notebooks | [Download — Python API](Download#python-api) |
| `cache()` | Return cache directory (base or asset subdir) | [Cache — Python API](Cache#python-api) |
| `cache_clear()` | Delete cached assets (all or a subdir) | [Cache — Python API](Cache#python-api) |
| `verify()` | Verify dataset structure or weights integrity | [Verify — Python API](Verify#python-api) |
| `cite()` | Get citation in chosen format | [Cite — Python API](Cite#python-api) |
| `train()` | Run training pipeline (WIP) | [Training](Training) |
| `test()` | Run test pipeline on a trained model (WIP) | [Test](Test) |
| `evaluate()` | Compute metrics between output and reference (WIP) | [Evaluate](Evaluate) |


# CLI overview

The CLI is available as `unreflectanything`, `unreflect`, or `ura`. Each command is documented on its own page with usage, options, and examples. The table below links to the **CLI section** of each command; the same pages also document the corresponding API.

```bash
unreflect --help
```

| Command | Description | Full reference |
|---------|-------------|-----------------|
| `unreflect inference INPUT` | Run model on image(s) | [Inference — CLI](Inference#command-line-interface) |
| `unreflect download` | Download weights, images, or notebooks | [Download — CLI](Download#command-line-interface) |
| `unreflect cache --dir / --clear` | Print cache path or clear cached assets | [Cache — CLI](Cache#command-line-interface) |
| `unreflect verify --dataset/--weights` | Verify dataset or weights | [Verify — CLI](Verify#command-line-interface) |
| `unreflect cite` | Print citation | [Cite — CLI](Cite#command-line-interface) |
| `unreflect completion` | Print or install shell completion (bash/zsh) | [Completion](Completion) |
| `unreflect train` | Run training pipeline (WIP) | [Training](Training) |
| `unreflect test` | Run test pipeline (WIP) | [Test](Test) |
| `unreflect evaluate OUTPUT REFERENCE` | Compute metrics (WIP) | [Evaluate](Evaluate) |
