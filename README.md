# 前沿模型技术报告

各大厂前沿模型技术报告的**中文深读**（LLM / VLM / 图像生成 / 视频生成），图文并茂，持续更新。

**在线阅读：[GitHub Pages](https://managerzhang10.github.io/frontier-model-tech-reports/)** · 仓库：https://github.com/ManagerZhang10/frontier-model-tech-reports

每篇深读都按同一套格式来写，方便扫读：

- Hero 与徽章（开源情况、规模、类别）
- 速览卡与 TL;DR
- 架构、**数据（最细）**、训练配方、评测
- 新在哪
- **对图像编辑数据 / 评测 / caption 的启示**
- 局限与存疑（含原文前后不一致之处）
- 论文原图 + 出处标签（每个关键数字都标表号 / 图号 / 章节号）

## 已发布深读

页面上的卡片与筛选以 [`reports.json`](./reports.json) 为准，也会在本表同步。

| 类别 | 模型 | 厂商 | 日期 | 原文 |
| --- | --- | --- | --- | --- |
| LLM | [Nemotron 3](./reports/llm/nemotron-3/) | NVIDIA | 2025-12-24 | [arXiv:2512.20856](https://arxiv.org/abs/2512.20856) |
| LLM | [Ministral 3](./reports/llm/ministral-3/) | Mistral | 2026-01-13 | [arXiv:2601.08584](https://arxiv.org/abs/2601.08584) |
| LLM | [Gemma 4](./reports/llm/gemma-4/) | Google DeepMind | 2026-07-02 | [arXiv:2607.02770](https://arxiv.org/abs/2607.02770) |
| LLM | [DeepSeek-V3.2](./reports/llm/deepseek-v3.2/) | DeepSeek | 2025-12-02 | [arXiv:2512.02556](https://arxiv.org/abs/2512.02556) |
| LLM | [MiMo-V2-Flash](./reports/llm/mimo-v2-flash/) | Xiaomi | 2026-01-06 | [arXiv:2601.02780](https://arxiv.org/abs/2601.02780) |
| LLM | [GLM-5](./reports/llm/glm-5/) | Zhipu AI | 2026-02-17 | [arXiv:2602.15763](https://arxiv.org/abs/2602.15763) |
| LLM（原生多模态） | [ERNIE 5.0](./reports/llm/ernie-5/) | ERNIE Team, Baidu | 2026-02-04 | [arXiv:2602.04705](https://arxiv.org/abs/2602.04705) |
| LLM | [Kimi K3](./reports/llm/kimi-k3/) | Kimi Team, Moonshot AI | 2026-07-27 | [arXiv:2607.24653](https://arxiv.org/abs/2607.24653) |
| LLM | [DeepSeek-V4](./reports/llm/deepseek-v4/) | DeepSeek | 2026-04-26 | [arXiv:2606.19348](https://arxiv.org/abs/2606.19348) |
| LLM | [DeepSeek-V4.1-Flash](./reports/llm/deepseek-v4.1-flash/) | DeepSeek | 2026-09-17 | [arXiv:2609.19969](https://arxiv.org/abs/2609.19969) |
| LLM | [MiniMax-M2 Series](./reports/llm/minimax-m2/) | MiniMax | 2026-05-26 | [arXiv:2605.26494](https://arxiv.org/abs/2605.26494) |
| LLM（稀疏注意力方法） | [MiniMax Sparse Attention (M3)](./reports/llm/minimax-msa-m3/) | MiniMax | 2026-06-11 | [arXiv:2606.13392](https://arxiv.org/abs/2606.13392) |
| LLM | [Nemotron 3.5 Super and Lightning](./reports/llm/nemotron-3.5-super/) | NVIDIA | 2026-10-28 | [arXiv:2610.38095](https://arxiv.org/abs/2610.38095) |
| LLM（模型卡） | [Seed2.0](./reports/llm/seed2.0/) | ByteDance Seed | 2026-06-30 | [arXiv:2607.00248](https://arxiv.org/abs/2607.00248) |
| LLM | [Olmo 3](./reports/llm/olmo-3/) | Ai2 / Olmo Team | 2025-12-15 | [arXiv:2512.13961](https://arxiv.org/abs/2512.13961) |
| VLM | [Qwen3-VL](./reports/vlm/qwen3-vl/) | Qwen Team | 2025-11-26 | [arXiv:2511.21631](https://arxiv.org/abs/2511.21631) |
| VLM | [可灵：视频生成背后的多模态理解](./reports/vlm/kling-understanding/) | Kling Team, Kuaishou Technology | 2026-11-03 | [arXiv:2611.04916](https://arxiv.org/abs/2611.04916) |
| VLM | [Qwen3.5-Omni](./reports/vlm/qwen3.5-omni/) | Qwen Team | 2026-04-17 | [arXiv:2604.15804](https://arxiv.org/abs/2604.15804) |
| VLM | [Kimi K2.5](./reports/vlm/kimi-k2.5/) | Kimi Team, Moonshot AI | 2026-02-02 | [arXiv:2602.02276](https://arxiv.org/abs/2602.02276) |
| VLM | [GLM-5V-Turbo](./reports/vlm/glm-5v-turbo/) | Z.ai & Tsinghua University | 2026-04-29 | [arXiv:2604.26752](https://arxiv.org/abs/2604.26752) |
| VLM | [STEP3-VL-10B](./reports/vlm/step3-vl-10b/) | StepFun | 2026-01-14 | [arXiv:2601.09668](https://arxiv.org/abs/2601.09668) |
| VLM | [Keye-VL-2.0](./reports/vlm/keye-vl-2.0/) | Keye Team, Kuaishou Group | 2026-06-09 | [arXiv:2606.10651](https://arxiv.org/abs/2606.10651) |
| VLM（Omni） | [Nemotron 3 Nano Omni](./reports/vlm/nemotron-3-nano-omni/) | NVIDIA | 2026-04-27 | [arXiv:2604.24954](https://arxiv.org/abs/2604.24954) |
| VLM（统一多模态） | [LongCat-Next](./reports/vlm/longcat-next/) | Meituan LongCat Team | 2026-03-29 | [arXiv:2603.27538](https://arxiv.org/abs/2603.27538) |
| VLM（嵌入模型） | [Clipstral](./reports/vlm/clipstral/) | Mistral AI | 2026-11-30 | [arXiv:2611.40240](https://arxiv.org/abs/2611.40240) |
| VLM（语音 / 短记） | [【短记】Gemini 4 Audio（Live / Live Translate）](./reports/vlm/gemini-4-audio-card/) | Google DeepMind | 2026-12-02 | [官方模型卡](https://deepmind.google/models/model-cards/gemini-4-audio/) |
| VLM（视觉编码器） | [CausalViT](./reports/vlm/causalvit/) | KlingAI Research, Kuaishou | 2026-12-07 | [arXiv:2612.11463](https://arxiv.org/abs/2612.11463) |
| VLM（全模态嵌入模型） | [WeMM-Embedding-Omni](./reports/vlm/wemm-embedding-omni/) | WeChat Vision, Tencent | 2026-12-09 | [arXiv:2612.15097](https://arxiv.org/abs/2612.15097) |
| VLM（音频 caption 模型） | [Qwen-Audio-3.1-Captioner](./reports/vlm/qwen-audio-3.1-captioner/) | Qwen-Audio Team, Alibaba | 2026-12-09 | [arXiv:2612.14740](https://arxiv.org/abs/2612.14740) |
| 多模态（离线 / 流式视频理解） | [TileStream](./reports/vlm/tilestream/) | HKU & Tencent Youtu Lab | 2026-12-15 | [arXiv:2612.24502](https://arxiv.org/abs/2612.24502) |
| 语音同传（开放权重 · 归入 VLM） | [LIVoice-Simul](./reports/vlm/livoice-simul/) | IEGG, Tencent | 2026-12-16 | [arXiv:2612.26159](https://arxiv.org/abs/2612.26159) |
| 多模态（短记 · 全双工音视频系统卡） | [【短记】GPT-Live-1.2 System Card](./reports/vlm/gpt-live-1.2-card/) | OpenAI | 2026-12-18 | [安全中心](https://deploymentsafety.openai.com/gpt-live-1-2) · [PDF](https://deploymentsafety.openai.com/gpt-live-1-2/gpt-live-1-2.pdf) |
| 语音（多人说话人归属转写 · 开放权重 · 归入 VLM） | [dots.scribe](./reports/vlm/dots-scribe/) | dots, Xiaohongshu Inc. & X-LANCE Lab, SJTU | 2026-12-22 | [arXiv:2612.37240](https://arxiv.org/abs/2612.37240) |
| LLM（短记） | [【短记】Gemini 3 Pro Model Card](./reports/llm/gemini-3-pro-card/) | Google DeepMind | 2025-11（目录取 2025-11-01） | [官方 PDF](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-3-Pro-Model-Card.pdf) |
| LLM（短记） | [【短记】GPT-5.5 System Card](./reports/llm/gpt-5.5-card/) | OpenAI | 2026-04-23 | [官方 PDF](https://deploymentsafety.openai.com/gpt-5-5/gpt-5-5.pdf) |
| LLM（短记） | [【短记】Claude Opus 5.5 System Card](./reports/llm/claude-opus-5.5-card/) | Anthropic | 2026-09-22 | [官方 PDF](https://www-cdn.anthropic.com/fc1b44717c85dc068bc6ba5024219938094694bd/Claude%20Opus%205.5%20System%20Card.pdf) |
| LLM（短记） | [【短记】Qwen4-Max](./reports/llm/qwen4-max/) | Alibaba / Qwen | 2026-11-16 | [官方新闻稿](https://www.alibabagroup.com/en-US/document-2060139246777270272) |
| LLM（短记） | [【短记】GPT-6.2 Astra / Sol System Card](./reports/llm/gpt-6.2-card/) | OpenAI | 2026-11-17 | [官方 PDF](https://deploymentsafety.openai.com/gpt-6-2-astra-sol/gpt-6-2-astra-sol.pdf) |
| LLM（短记） | [【短记】Gemini 4 Neon Model Card](./reports/llm/gemini-4-neon-card/) | Google DeepMind | 2026-11-18（博客发布日；卡内仅标 2026-11） | [官方 PDF](https://storage.googleapis.com/deepmind-media/Model-Cards/Gemini-4-Neon-Model-Card.pdf) |
| LLM（多语种翻译） | [Hy-MT3](./reports/llm/hy-mt3/) | Tencent Hunyuan Team | 2026-11-20 | [arXiv:2611.27673](https://arxiv.org/abs/2611.27673) |
| LLM（短记） | [【短记】Claude Fable 5.2 / Mythos 5.2 System Card](./reports/llm/claude-fable-5.2-card/) | Anthropic | 2026-11-09 | [官方 PDF](https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf) |
| LLM（短记） | [【短记】GLM-5.4](./reports/llm/glm-5.4-blog/) | Zhipu AI | 2026-11-23 | [官方博客](https://z.ai/blog/glm-5.4) |
| LLM（原生多模态） | [MiniMax-M4](./reports/llm/minimax-m4/) | MiniMax | 2026-12-03（GitHub 首次提交 PDF；博客 2026-12-04） | [技术报告 PDF](https://raw.githubusercontent.com/MiniMax-AI/MiniMax-M4/main/docs/MiniMax_M4_Technical_Report.pdf) · [arXiv:2612.11484](https://arxiv.org/abs/2612.11484)（v1 2026-12-07） |
| LLM（短记） | [【短记】Qwen4-35B-A3B](./reports/llm/qwen4-35b-a3b/) | Qwen Team, Alibaba | 2026-12-04（HF 博客发布日） | [HF 模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [HF 博客](https://huggingface.co/blog/qwen4) |
| LLM（短记） | [【短记】Amazon Ergo](./reports/llm/amazon-ergo-card/) | Amazon Frontier Model Research | 2026-12-01 | [HF 模型卡](https://huggingface.co/Amazon-FMR/Ergo) · [AWS 模型卡](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) |
| LLM（短记） | [【短记】GPT-6.3 Astra System Card](./reports/llm/gpt-6.3-astra-card/) | OpenAI | 2026-12-11 | [官方 PDF](https://deploymentsafety.openai.com/gpt-6-3-astra/gpt-6-3-astra.pdf) |
| 语言模型（短记 · 开放权重） | [【短记】Mistral 5（Nano & Flash）](./reports/llm/mistral-5-blog/) | Mistral AI | 2026-12-17 | [官方博客](https://mistral.ai/news/mistral-5/) · [发布说明](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview) |
| 语言模型（短记 · 模型卡） | [【短记】Gemini Helium](./reports/llm/gemini-helium-card/) | Google DeepMind | 2026-12-18 | [官方模型卡](https://deepmind.google/models/model-cards/gemini-helium/) · [官方博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) |
| 语言模型（短记 · Agentic Coding） | [【短记】Nemotron-Labs Cascade-3](./reports/llm/nemotron-labs-cascade-3/) | NVIDIA | 2026-12-18 | [项目页](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/) · [HF 模型卡](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) |
| LLM（短记 · 系统卡） | [【短记】Claude Opus 5.6 / Sonnet 5.6](./reports/llm/claude-opus-5.6-card/) | Anthropic | 2026-12-21 | [官方系统卡 PDF](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card) |
| LLM（短记 · 系统卡补充） | [【短记】GPT-Ada](./reports/llm/gpt-ada-card/) | OpenAI | 2026-12-21 | [安全中心](https://deploymentsafety.openai.com/gpt-ada) · [PDF](https://deploymentsafety.openai.com/gpt-ada/gpt-ada.pdf) |
| LLM（短记 · 系统卡） | [【短记】GPT-6.2 Cyber System Card](./reports/llm/gpt-6.2-cyber-card/) | OpenAI | 2026-12-21 | [安全中心](https://deploymentsafety.openai.com/gpt-6-2-cyber) · [PDF](https://deploymentsafety.openai.com/gpt-6-2-cyber/gpt-6-2-cyber.pdf) |
| 语言模型（短记 · 官方博客） | [【短记】Kimi K3.2 Flash](./reports/llm/kimi-k3.2-flash-blog/) | Moonshot AI（Kimi） | 2026-12-22 | [官方博客](https://www.kimi.com/blog/kimi-k3-2-flash) |
| 语言模型（短记 · 开放权重 · HF 模型卡） | [【短记】Hy4.1 flash](./reports/llm/hy4.1-flash-card/) | Tencent Hunyuan | 2026-12-22（HF 仓库创建日） | [HF 模型卡](https://huggingface.co/tencent/Hy4.1-flash) |
| 图像生成 | [Z-Image](./reports/image/z-image/) | Alibaba Group / Z-Image Team | 2025-11-27 | [arXiv:2511.22699](https://arxiv.org/abs/2511.22699) |
| 图像生成（短记） | [【短记】FLUX.2](./reports/image/flux-2/) | Black Forest Labs | 2025-11-25 | [官方博客](https://bfl.ai/blog/flux-2) · [VAE 博文](https://bfl.ai/techblog/representation-comparison) |
| 图像生成 / 编辑 | [FireRed-Image-Edit](./reports/image/firered-image-edit/) | 小红书 Super Intelligence Team | 2026-02-12 | [arXiv:2602.13344](https://arxiv.org/abs/2602.13344) |
| 图像生成 / 编辑 | [Qwen-Image-2.0](./reports/image/qwen-image-2.0/) | Qwen Team | 2026-05-11 | [arXiv:2605.10730](https://arxiv.org/abs/2605.10730) |
| 图像生成 / 编辑 | [Wan-Image](./reports/image/wan-image/) | Wan Team, Alibaba Group | 2026-04-21 | [arXiv:2604.19858](https://arxiv.org/abs/2604.19858) |
| 图像生成 / 编辑 | [LongCat-Image](./reports/image/longcat-image/) | Meituan LongCat Team | 2025-12-08 | [arXiv:2512.07584](https://arxiv.org/abs/2512.07584) |
| 图像生成 | [ERNIE-Image](./reports/image/ernie-image/) | ERNIE Team, Baidu | 2026-05-25 | [arXiv:2605.25347](https://arxiv.org/abs/2605.25347) |
| 图像生成 / 编辑 | [Qwen-Image-2.0-RL](./reports/image/qwen-image-2.0-rl/) | Qwen Team | 2026-06-25 | [arXiv:2606.27608](https://arxiv.org/abs/2606.27608) |
| 统一多模态 | [InternVL-U](./reports/image/internvl-u/) | Shanghai AI Laboratory 等 | 2026-03-10 | [arXiv:2603.09877](https://arxiv.org/abs/2603.09877) |
| 图像评测基准 | [Qwen-Image-Bench](./reports/image/qwen-image-bench/) | Qwen Team | 2026-05-27 | [arXiv:2605.28091](https://arxiv.org/abs/2605.28091) |
| 图像生成（高分辨率；研究型论文） | [Qwen-Image-HD](./reports/image/qwen-image-hd/) | Qwen Team, Alibaba | 2026-11-24 | [arXiv:2611.32736](https://arxiv.org/abs/2611.32736) |
| 图像生成（Agentic 创作；系统论文） | [Nemotron-Labs-VisualCreation](./reports/image/nemotron-labs-visualcreation/) | NVIDIA | 2026-11-23 | [arXiv:2611.31358](https://arxiv.org/abs/2611.31358) |
| 图像生成（短记） | [【短记】FLUX 3.1 Image](./reports/image/flux-3.1-blog/) | Black Forest Labs | 2026-12-03 | [官方博客](https://bfl.ai/blog/flux-3-1) |
| 图像生成 / 编辑（端侧） | [DreamLite2](./reports/image/dreamlite2/) | ByteDance | 2026-12-08 | [arXiv:2612.12225](https://arxiv.org/abs/2612.12225) |
| 图像生成 / 编辑（短记） | [【短记】Nano Banana 3](./reports/image/nano-banana-3-card/) | Google DeepMind | 2026-12-08 | [官方模型卡](https://deepmind.google/models/model-cards/nano-banana-3/) · [官方博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) |
| 视频生成 | [HunyuanVideo 1.5](./reports/video/hunyuanvideo-1.5/) | Tencent Hunyuan Foundation Model Team | 2025-11-24 | [arXiv:2511.18870](https://arxiv.org/abs/2511.18870) |
| 视频生成 | [Kling-Omni](./reports/video/kling-omni/) | Kling Team, Kuaishou Technology | 2025-12-18 | [arXiv:2512.16776](https://arxiv.org/abs/2512.16776) |
| 视频生成 | [Seedance 2.0](./reports/video/seedance-2.0/) | ByteDance Seed | 2026-04-15 | [arXiv:2604.14148](https://arxiv.org/abs/2604.14148) |
| 视频生成（音画联合） | [Seedance 1.5 pro](./reports/video/seedance-1.5-pro/) | ByteDance Seed | 2025-12-15 | [arXiv:2512.13507](https://arxiv.org/abs/2512.13507) |
| 视频生成（音画联合） | [LTX-2](./reports/video/ltx-2/) | Lightricks | 2026-01-06 | [arXiv:2601.03233](https://arxiv.org/abs/2601.03233) |
| 实时交互音视频 | [Wan-Streamer](./reports/video/wan-streamer/) | Wan Team, Alibaba Group | 2026-06-23 | [arXiv:2606.25041](https://arxiv.org/abs/2606.25041) |
| 世界模型 / 视频与动作 | [Cosmos 3](./reports/video/cosmos-3/) | NVIDIA | 2026-06-01 | [arXiv:2606.02800](https://arxiv.org/abs/2606.02800) |


更多候选见 [`CANDIDATES.md`](./CANDIDATES.md)。更新记录见 [`CHANGELOG.md`](./CHANGELOG.md)。

## 这个站点怎么做出来的

1. 从 arXiv（或厂商官方 PDF）下载技术报告，抽出文本，并从 PDF 中裁出关键原图。
2. 用统一的 HTML 提示词，由 Claude Code 根据原文起草图文深读。
3. 对照原文文本核对数字，修正不一致；发布日期一律采用 arXiv v1 的 published 日期。
4. 共享样式与主题脚本在 [`assets/`](./assets/)，每篇报告位于 `reports/<类别>/<slug>/`，可在 GitHub Pages 上独立打开。

欢迎指出事实错误或推荐下一篇应该覆盖的报告。
