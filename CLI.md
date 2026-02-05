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
