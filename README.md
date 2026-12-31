# Qwen4-35B-A3B Heretic · Google Colab L4 (24GB) 部署脚本

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/laokaijieshuo/qwen4-colab-l4/blob/main/Qwen4_35B_A3B_Heretic_Colab_L4.ipynb)

一键在 **Google Colab L4 (24GB)** 上部署 **Qwen4-35B-A3B Heretic**（GGUF），通过 **Cloudflare Tunnel** 暴露 OpenAI 兼容的 `/v1/chat/completions` 接口及 `llama-server` 自带 Web UI，支持 **SillyTavern / DSH / Chatbox / OpenAI SDK** 等本地客户端接入。

## 特点

- **省计算单元流程**：先用纯 **CPU** 运行时下载模型到 Google Drive 并强制刷盘落盘，再切 **L4 GPU** 跑推理；编译好的 `llama-server` 自动缓存到 Drive，后续启动秒恢复。
- **针对 Qwen4 架构优化**：将 ~20.5B Engram/n-gram 嵌入表（`per_layer_token_embd`）留在 CPU/RAM/mmap，骨干完整卸载至 L4 24GB（`-ngl 99`）；默认 **64K（65536）上下文 + `q8_0` KV Cache + Flash Attention**，可选调整至 128K。
- **自动量化选型与分片拉取**：优先匹配 `UD-IQ4_XS` / `IQ4_XS`，无则回退 `Q4_K_M` / `UD-Q4_K_XL` / `Q4_K_S`，跳过 `IQ3`/`IQ2`/`FP16`/`BF16`，自动拉全分片且保留带 `MTP` 的主权重。
- **实测避坑已全部修复**：
  - 兼容纯 CPU 运行时（安全检测 `nvidia-smi`）
  - 下载后默认执行 `drive.flush_and_unmount()`，防止 Drive FUSE 缓存未上传完就切运行时导致 32GB 模型丢失
  - `llama-server` 编译默认移除耗时的 `-DGGML_CUDA_FA_QUANTS=all`（默认已含 `f16`/`bf16`/`q8_0`/`q4_0`），并实时流式打印编译进度
  - 启动前动态探测 `llama-server --help`，自动兼容 `-fa on` / `-fa` 及可选 CLI 参数
  - 支持定时/手动 `runtime.unassign()` 防止挂机扣费

## 使用步骤

1. 点击上方 **Open In Colab** 徽章直接打开 `Qwen4_35B_A3B_Heretic_Colab_L4.ipynb`。
2. **纯 CPU 运行时**：依次运行 **第 1 步 → 第 2A 步 → 第 2B 步**，耐心等待 `drive.flush_and_unmount()` 变绿勾（确保 32GB 真正落盘到云端）。
3. **切换到 L4 GPU 运行时**：依次运行 **第 1 步 → 第 2C 步 → 第 3 步**（第 3 步会自动补下 `cloudflared` 并复制模型到本地 SSD）。
4. 复制打印出来的地址接入客户端：
   - **SillyTavern / DSH / OpenAI SDK**：`Base URL` 填 `https://xxxx.trycloudflare.com/v1`，`Model Name` 填 `qwen4-35b-a3b-heretic`；DSH 最大输出 token 建议填 **`8192`**（开思考模式建议 **`16384`**），上下文窗口填 **`65536`**。
   - **`llama-server` 自带 Web UI**：浏览器打开去掉 `/v1` 的 `https://xxxx.trycloudflare.com/`。
5. **用完务必手动运行第 4 步**释放 L4 实例（**切勿在运行第 3 步后点“全部运行”！**）。

## 免责声明

`Heretic` 系列权重经过去审查/安全对齐大幅削减处理，仅供研究、个人学习与测试使用。请勿用于公开或面向最终用户的服务；使用者需自行评估生成内容并承担相应合规责任。
