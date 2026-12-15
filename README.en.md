# ComfyUI to Python

[简体中文](README.md) · English

## About

Export a ComfyUI graph as a Python script from the canvas. Edit inputs and loop over parameter values for batch runs.

**Features**

- Python export from the canvas toolbar with `Save As Script`
- Editable script inputs for repeated workflow runs

## Examples

<details>
<summary>Export a workflow for batch runs</summary>

![Export a workflow for batch runs (Chinese diagram)](docs-cn/art/workflow.svg)

</details>

<details>
<summary>Export a Python script from the File menu</summary>

![Export a Python script from the File menu](images/save_as_script.png)

</details>

<details>
<summary>Inspect an SDXL graph before conversion</summary>

![Inspect an SDXL graph before conversion](images/SDXL-UI-Example.PNG)

</details>

## Usage

1. Build a workflow on the canvas.
2. Run it and verify the output.
3. Choose Save As Script.
4. Edit the script for batch runs.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-to-python-extension-offline@2.1.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI to load the extension.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
