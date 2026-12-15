# ComfyUI to Python

简体中文 · [English](README.en.md)

## 简介

把 ComfyUI 画布上的工作流导出为 Python 脚本，便于在脚本中修改输入、遍历参数或接入批处理。

**主要功能**

- 从画布工具栏用 `Save As Script` 导出 Python 脚本
- 导出的脚本可修改输入，重复运行同一工作流

## 示例

<details>
<summary>导出脚本批量运行工作流</summary>

![导出脚本批量运行工作流](docs-cn/art/workflow.svg)

</details>

<details>
<summary>从文件菜单导出 Python 脚本</summary>

![从文件菜单导出 Python 脚本](images/save_as_script.png)

</details>

<details>
<summary>查看待转换的 SDXL 工作流</summary>

![查看待转换的 SDXL 工作流](images/SDXL-UI-Example.PNG)

</details>

## 使用方法

先在画布上跑通工作流，再从界面选择 Save As Script 导出脚本。把文件路径或采样参数改成循环变量，即可批量处理一组素材。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-to-python-extension-offline@2.1.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后加载扩展。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-to-python-extension-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-to-Python-Extension](https://github.com/pydn/ComfyUI-to-Python-Extension) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
