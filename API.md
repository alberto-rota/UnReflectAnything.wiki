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
