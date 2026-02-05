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
