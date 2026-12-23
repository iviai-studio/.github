<p align="center">
  <img src="https://raw.githubusercontent.com/iviau-ai-studio/iviau-ai-studio/main/img/banner.png" alt="IVIAU AI Studio" width="760" />
</p>

<h3 align="center">Image, Video and Audio AI Studio</h3>

<p align="center">
  Open AI media orchestration studio for <strong>ComfyUI</strong> workflows across <strong>RunPod Serverless</strong>, <strong>RunPod Pods</strong>, <strong>Comfy Cloud</strong>, and future self-hosted / multi-cloud GPU servers.
</p>

<p align="center">
  <a href="https://iviau.org">Website (iviau.org)</a> ·
  <a href="https://github.com/iviau-ai-studio/iviau-ai-studio">Desktop &amp; Web App</a> ·
  <a href="https://github.com/iviau-ai-studio/iviau-server">IVIAU Server (V2)</a> ·
  <a href="https://github.com/iviau-ai-studio/iviau-server-base">Base Runtime Image</a>
</p>

---

## Repositories

| Repository | Description | License |
| :--- | :--- | :--- |
| **[iviau-ai-studio](https://github.com/iviau-ai-studio/iviau-ai-studio)** | Desktop (Electron) and Web (React + FastAPI) application for orchestrating AI Image, Video, and Audio workflows, with local media library, video editor, batch runner, and cloud control center. | BSL 1.1 *(derived from [huchukato/ForgeHub](https://github.com/huchukato/ForgeHub))* |
| **[iviau-server](https://github.com/iviau-ai-studio/iviau-server)** | Provider-agnostic V2 ComfyUI multi-model server (Serverless + Pod + future Vast.ai / self-hosted deployments) with modular model profiles and live introspection. | Apache 2.0 |
| **[iviau-server-base](https://github.com/iviau-ai-studio/iviau-server-base)** | Clean CUDA 13.0 + PyTorch 2.10 + ComfyUI base container image powering `iviau-server`. | Apache 2.0 |

---

## Key Capabilities

- **Multi-Modal Generation (Image, Video & Audio):** Run Qwen Image 2.1, Krea 2, Pony/SDXL, MiniMax H3 (Video + Audio), LTX 2.5, TTS, and RelayVSR x2 workflows from a unified form interface.
- **Multi-Backend Execution:** Dispatch jobs to **RunPod Serverless**, **RunPod Pods**, **RunPod Public Endpoints**, and **Comfy Cloud**, with autonomous background job polling and SQLite persistence.
- **RunPod Control Center:** Manage Serverless endpoints, Pods, GPU scaling, real-time logs, S3/R2 storage offload, and Global/Network Volume model lifecycle directly inside the app.
- **Workflow Studio & Live Preview:** Inspect and run V2 API graphs, import/transpile V1 workflows, and monitor real-time SSE previews with ETA and estimated cost metrics.
- **Media Library & Local Video Editor:** Full-text search (FTS5), tags, collections, A/B comparison, privacy toggle, and a built-in timeline video editor (`.iviauproj.json` / `.fhproj.json`) with trim, speed/reverse/boomerang, transitions, and lossless frame capture.
- **Prompt Tooling:** Backend wildcard expansion, QwenVL image descriptor & prompt enhancer, LLM prompt assist, and bidirectional prompt translator.

---

## Screenshots

<!-- SCREENSHOT: Main Workspace & Generation View -->
> *[Placeholder — Add screenshot of the Main Generation Workspace & Live Preview here]*

<!-- SCREENSHOT: RunPod Control Center -->
> *[Placeholder — Add screenshot of the RunPod Control Center (Compute, Logs & Volume Lifecycle) here]*

<!-- SCREENSHOT: Output Media Library & Lightbox -->
> *[Placeholder — Add screenshot of the Media Library, Tags/Collections & A/B Compare here]*

<!-- SCREENSHOT: Local Video Editor -->
> *[Placeholder — Add screenshot of the Local Video Editor Timeline & Dual-Deck Preview here]*

<!-- SCREENSHOT: Workflow Studio & Prompt Translator -->
> *[Placeholder — Add screenshot of Workflow Studio / Prompt Translator here]*

---

## Container Images

Published automatically to both **GitHub Container Registry (GHCR)** and **Docker Hub**:

- `ghcr.io/iviau-ai-studio/iviau-server:latest` · `docker.io/marcoscmonteiro/iviau-server:latest`
- `ghcr.io/iviau-ai-studio/iviau-server-base:cu130-pt210` · `docker.io/marcoscmonteiro/iviau-server-base:cu130-pt210`

---

## Attribution & Open Ecosystem

**IVIAU AI Studio** is an independent project. The desktop/web application is derived from [ForgeHub](https://github.com/huchukato/ForgeHub) (`© 2025 huchukato`) under the **Business Source License 1.1** (transitioning to Apache 2.0 per its Change Date), preserving full license compliance and bidirectional code exchange with upstream. The server and base runtime repositories (`iviau-server` and `iviau-server-base`) are original works licensed under **Apache License 2.0**.
