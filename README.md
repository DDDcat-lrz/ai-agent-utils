# AI Agent Utilities

用于保存和复用学习 AI Agent、Ollama 与本地大模型时使用的小工具。

## `check_compatibility.py`

这个脚本来自《AI Agent 开发实战》项目实验 2-1，用来检查当前计算机是否适合运行 vLLM，并根据操作系统、NVIDIA GPU、CUDA 和 PyTorch 状态给出建议。仓库根目录的版本增加了 Windows 输出编码兼容处理，避免中文 Windows 的 GBK 终端因为 emoji 抛出 `UnicodeEncodeError`。

当前逻辑：

- 原生 Windows：推荐使用 Ollama；如需 vLLM，使用 WSL2 或 Linux 容器。
- Linux 且 PyTorch CUDA 可用：可以使用 vLLM。
- macOS 或没有 CUDA 的 Linux：推荐使用 Ollama。

### 运行

只检查系统基本情况：

```powershell
python check_compatibility.py
```

如果还希望脚本验证 PyTorch CUDA，请在相应 Python 环境中安装 PyTorch 后再次运行。

上游未经修改的版本保存在 [`upstream/check_compatibility.py`](upstream/check_compatibility.py)。

### 结果怎么看

- `NVIDIA GPU found`：系统能够通过 `nvidia-smi` 发现 NVIDIA 显卡。
- `PyTorch CUDA is available`：当前 Python 环境中的 PyTorch 能够调用 CUDA。
- 在 Windows 看到推荐 Ollama 是正常的：官方 vLLM 主要面向 Linux。

## 来源

原始文件：

- 项目：[bojieli/ai-agent-book](https://github.com/bojieli/ai-agent-book)
- 路径：`chapter2/local_llm_serving/check_compatibility.py`
- 保存日期：2026-07-29

代码根据上游项目的 Apache License 2.0 保存与使用，许可证见 [`LICENSE`](LICENSE)。
