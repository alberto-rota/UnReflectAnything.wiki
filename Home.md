# UnReflectAnything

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

- **CLI:** Use `unreflectanything`, `unreflect`, or `ura` (they are equivalent). Example: `unreflect inference input.png -o output.png`
- **API:** Import from the `unreflectanything` package. Example: `from unreflectanything import inference; inference("input.png", output="output.png")`
