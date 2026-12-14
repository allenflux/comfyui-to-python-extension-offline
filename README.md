<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="ComfyUI to Python · 将画布工作流导出为可编辑的脚本"></h1>

<p align="center"><a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

把 ComfyUI 画布上的工作流导出为 Python 脚本，便于在脚本中修改输入、遍历参数或接入批处理。从界面里的 Save As Script 进入导出流程。

## 使用示例

![在画布搭建工作流 → 运行一次核对输出 → 选择另存为脚本 → 修改脚本批量运行](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **2.1.5**　·　**界面或启动扩展**　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-to-python-extension-offline@2.1.5 --mode local --no-deps --exit-on-fail
```

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
