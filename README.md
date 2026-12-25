<p align="center">
  <a href="https://beatapi.io/happywan-api?utm_source=github&utm_medium=referral&utm_campaign=happywan-comfyui">
    <img src="assets/banner.svg" alt="HappyWan / Black Falcon ComfyUI Custom Nodes by BeatAPI" width="100%" />
  </a>
</p>

# HappyWan / Black Falcon ComfyUI Custom Nodes — Zero-VRAM Cloud Inference (by BeatAPI)

[![CI](https://github.com/BeatAPI/happywan-comfyui/actions/workflows/ci.yml/badge.svg)](https://github.com/BeatAPI/happywan-comfyui/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/BeatAPI/happywan-comfyui?style=flat-square&color=1258ff)](https://github.com/BeatAPI/happywan-comfyui/releases)
[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/happywan-api)
[![ComfyUI Custom Nodes](https://img.shields.io/badge/ComfyUI-Custom%20Nodes-10b981?style=flat-square)](https://github.com/BeatAPI/happywan-comfyui)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

**[HappyWan API](https://beatapi.io/happywan-api?utm_source=github&utm_medium=referral&utm_campaign=happywan-comfyui) · [200+ Prompts Gallery (Web)](https://beatapi.io/happywan-prompts?utm_source=github&utm_medium=referral&utm_campaign=happywan-comfyui) · [Prompt Gallery (GitHub)](https://github.com/BeatAPI/awesome-happywan-prompts) · [API Starter Kit](https://github.com/BeatAPI/happywan-api) · [MCP Server](https://github.com/BeatAPI/happywan-mcp) · [n8n Node](https://github.com/BeatAPI/n8n-nodes-happywan)**

[![HappyWan API Pricing Compared: $6.35 vs $9.00 for 45s 1080p](https://img.youtube.com/vi/Qnx6AUbfR9Y/maxresdefault.jpg)](https://www.youtube.com/watch?v=Qnx6AUbfR9Y)

**Watch & Listen:** [YouTube Video](https://www.youtube.com/watch?v=Qnx6AUbfR9Y) · [Listen on Spotify (EP03)](https://open.spotify.com/episode/2kii9XG2Zqzkv6Bv00CXoa) · [200+ Live Prompts Gallery](https://beatapi.io/happywan-prompts?utm_source=github&utm_medium=referral&utm_campaign=happywan-comfyui)

Run **BeatAPI's HappyWan / Black Falcon pipeline** (`happywan`) inside ComfyUI with **zero local GPU VRAM** and **zero third-party HTTP dependencies** (built on Python's stdlib `urllib.request`). Local ComfyUI `IMAGE` tensors are encoded to PNG and uploaded automatically via BeatAPI `POST /v1/files`.

- **Live Model Page & Playground:** [beatapi.io/happywan-api](https://beatapi.io/happywan-api?utm_source=github&utm_medium=referral&utm_campaign=happywan-comfyui)
- **200+ Real HappyWan Prompts & 45s Examples:** [beatapi.io/happywan-prompts](https://beatapi.io/happywan-prompts?utm_source=github&utm_medium=referral&utm_campaign=happywan-comfyui) · [BeatAPI/awesome-happywan-prompts](https://github.com/BeatAPI/awesome-happywan-prompts)
- **All BeatAPI Models:** [beatapi.io/models](https://beatapi.io/models?utm_source=github&utm_medium=referral&utm_campaign=happywan-comfyui)
- **Get a BeatAPI API Key:** [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys?utm_source=github&utm_medium=referral&utm_campaign=happywan-comfyui)

## Architecture

```mermaid
flowchart LR
  A["ComfyUI Canvas (Local IMAGE Tensors)"] --> B["BeatAPI HappyWan Custom Nodes"]
  B -->|"Optional local media"| C["POST /v1/files"]
  C -->|"Public HTTPS URL"| B
  B -->|"Idempotency-Key + model=happywan"| D["POST /v1/videos/tasks"]
  D -->|"task_id"| E["Poll GET /v1/tasks/{id} or Webhook"]
  E -->|"succeeded"| F["MP4 Video URL + Usage Receipt"]
  E -->|"failed / moderated"| G["100% Automatic Refund"]
```

## Included Node & Parameters (`BeatAPIHappyWanVideoNode`)

Category: **`BeatAPI/HappyWan`**

- **`BeatAPIHappyWanVideoNode`** — Generates video on BeatAPI (`POST /v1/videos/tasks`), uploads ComfyUI `IMAGE` tensors via `POST /v1/files`, and returns `video_url` + `task_id`.
- **`BeatAPIHappyWanVideoSaver`** — Downloads `video_url` directly into ComfyUI's `output/` folder as a local `.mp4` file (zero external packages) and returns `(file_path, bytes_written)`.

| Input / Output | Direction | Type | Description |
| --- | --- | --- | --- |
| `prompt` | Required | `STRING` | Generation script (up to 20,000 chars). |
| `model` | Required | `ENUM` | Selectable live models: `happywan`. |
| `duration` | Required | `INT` | Clip length in whole seconds (4–45s). |
| `resolution` | Required | `ENUM` | Output tier: `480p`, `720p`, `1080p`. |
| `aspect_ratio` | Required | `ENUM` | Aspect ratio (`16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`, `adaptive`). |
| `first_frame` / `last_frame` | Optional | `IMAGE` | Local ComfyUI tensors auto-uploaded to BeatAPI `POST /v1/files`. |
| `reference_video_url` / `reference_audio_url` | Optional | `STRING` | Public HTTPS reference media URLs for omni-modal guidance. |
| `custom_model_override` | Optional | `STRING` | Override model slug at runtime (or set `BEATAPI_MODEL` env var) for Day-0 switching. |
| `video_url` / `task_id` | Output | `STRING` | Final watermark-free MP4 URL and BeatAPI task receipt ID. |

## Installation

### Option 1: Git Clone (Recommended)

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/BeatAPI/happywan-comfyui.git
cd happywan-comfyui
pip install -r requirements.txt
```

Restart ComfyUI and search for **`BeatAPI HappyWan`** in the node menu.

### Option 2: API Key Configuration

Create a BeatAPI Bearer key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys), then either:
1. Export `BEATAPI_API_KEY="sk-your-beatapi-key"` before launching ComfyUI (recommended so keys are never stored inside saved workflow JSONs), **or**
2. Paste the key directly into the node's optional `api_key` widget for quick testing.

## Ready-to-Import ComfyUI Workflows

Drag and drop any JSON file from [`workflows/`](workflows/) directly onto your ComfyUI canvas:

- [`workflows/text-to-video.json`](workflows/text-to-video.json) — Prompt-only video generation outputting `video_url` and `task_id`.
- [`workflows/image-to-video.json`](workflows/image-to-video.json) — `LoadImage` wired into `first_frame` (uploads automatically to `POST /v1/files`).
- [`workflows/reference-to-video.json`](workflows/reference-to-video.json) — Subject/character consistency template ready for multi-modal reference URLs.

## Production Prompt & Workflow Cookbook (HappyWan)

HappyWan excels at **long single-pass scenes (up to 45s)** and **dense omni-modal reference anchoring (up to 70 files)**. Use these verified patterns on BeatAPI:

### Recipe 1: Multi-Shot 20s Commercial with Native Audio
> *"Opening wide shot of an artisanal espresso bar at sunrise as steam rises from a copper portafilter (0-6s). Smooth whip-pan to a barista pouring silky latte art in crisp macro slow-motion (6-13s). Pull back to a sunlit walnut counter as morning street ambiance and gentle espresso hiss fade in (13-20s). 35mm cinema lens, natural film grain."*
- Recommended params: `model: "happywan"`, `duration: 20`, `resolution: "1080p"`, `generate_audio: true` (`$2.824` on BeatAPI vs `$3.53` official list).

### Recipe 2: Character + Motion + Voice Anchoring (`@image1`, `@video1`, `@audio1`)
- Upload character sheets with `POST /v1/files` and cite them inline:
  > *"Keep the jacket silhouette and facial likeness from `@image1`, match the handheld Steadicam pacing of `@video1`, and align footsteps and ambient wind to `@audio1`."*
- Contract rule: whenever `reference_audios` is passed, pair it with at least one visual reference (`reference_images` or `reference_videos`).

### Recipe 3: Same-Endpoint Wardrobe Edit & Seamless Clip Extension
- **Edit (`task_type: "edit"`)**: Pass `reference_videos: [source_mp4]` + `prompt: "Replace the white linen shirt with matte olive suede while keeping the exact hand motion and studio lighting."`.
- **Extend (`task_type: "extend"`)**: Pass `reference_videos: [source_mp4]`, `duration: 10`, `aspect_ratio: "adaptive"` to seamlessly continue the final motion vector.

## Why Use BeatAPI for HappyWan?

| Capability | BeatAPI (`happywan`) | Typical Third-Party Wrappers |
| --- | --- | --- |
| **Verified Pay-As-You-Go Rates** | 480p: **$0.0353**/s · 720p: **$0.0706**/s · 1080p: **$0.1412**/s | Often marked up or bundled into expiring credits |
| **Pricing Benchmark** | Alibaba official list: $0.0441 / $0.0882 / $0.1765 per sec | Opaque credit multipliers |
| **Failed / Moderated Jobs** | **100% automatic refund** to balance | Frequently non-refundable |
| **Idempotency & Retries** | Native `Idempotency-Key` header prevents duplicate charges | Rare or manual |
| **Unified Multi-Model Gateway** | One Bearer key unlocks video, image, audio, and LLM routes on `api.beatapi.io` | Separate keys & schemas per vendor |
| **Zero-Code Day-0 Upgrade** | Override `BEATAPI_MODEL` when next-gen model ID ships | Hardcoded routes require rewrites |

## Verified Live BeatAPI Pricing

| Tier | BeatAPI Rate | Notes |
| --- | --- | --- |
| `480p` | **$0.0353** / second | $0.2824 per 8s clip (20% off Alibaba list) |
| `720p` | **$0.0706** / second | $0.5648 per 8s clip (20% off Alibaba list) |
| `1080p` | **$0.1412** / second | $1.1296 per 8s clip (20% off Alibaba list) |

## Live Gateway Contract & Practical Notes

- **Gateway Base URL:** `https://api.beatapi.io`
- **Create Task Endpoint:** `POST /v1/videos/tasks`
- **Task Status Endpoint:** `GET /v1/tasks/{task_id}`
- **Media Upload Endpoint:** `POST /v1/files` (raw binary body + exact `Content-Type` + explicit `Content-Length`)
- **Default Live Model:** `happywan` (selectable live models: `happywan`)
- Supports 4–45 second single-pass clips and up to 70 omni-modal references (50 images + 10 videos + 10 audio files).
- Audio references must be paired with at least one visual reference (`reference_images` or `reference_videos`).
- Built-in `task_type: "edit"` and `task_type: "extend"` run on the same `POST /v1/videos/tasks` endpoint.
- Requires a funded USD balance on BeatAPI (signup welcome credits do not cover HappyWan).

## Troubleshooting & HTTP Status Codes

| HTTP Status | Meaning | How to Fix |
| --- | --- | --- |
| `401 Unauthorized` | Missing or invalid `BEATAPI_API_KEY` | Generate or rotate your Bearer key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys). |
| `402 Payment Required` | Insufficient USD balance for selected tier | Top up your BeatAPI balance; failed jobs are refunded automatically. |
| `413 / 415` | Upload file exceeds size limit or unsupported MIME | Keep images/audio ≤ 50 MB and videos ≤ 100 MB; send raw bytes with exact `Content-Type` & `Content-Length`. |
| `422 Unprocessable Entity` | Parameter outside live model contract | Verify resolution, aspect ratio, duration, and reference counts against the live model spec. |
| `429 Too Many Requests` | Short-term burst rate limit hit | Respect `Retry-After` and reuse the same `Idempotency-Key` when retrying safely. |
| `status: "failed"` | Upstream render or safety check failed | Inspect `task.error.message`; BeatAPI automatically refunds failed tasks. |

## Frequently Asked Questions (FAQ)

### 1. Is HappyWan live on BeatAPI right now?
Yes. `happywan` is live in production on BeatAPI (`POST /v1/videos/tasks`) at 20% below Alibaba Cloud list rates with pay-as-you-go billing.

### 2. How much does it cost to run HappyWan via BeatAPI?
480p $0.0353/s · 720p $0.0706/s · 1080p $0.1412/s (20% off Alibaba official list). There is no monthly seat subscription—you only pay for succeeded output seconds.

### 3. How do I switch models when a new HappyWan model ID launches?
Set `BEATAPI_MODEL=<new-model-id>` (or pass the `model` parameter directly in your ComfyUI custom node pack). Because BeatAPI normalizes `POST /v1/videos/tasks` and `GET /v1/tasks/{task_id}`, your integration keeps working without rewriting request or polling logic.

### 4. Does this support reference images, videos, audio, and watermark-free output?
Yes. Live `happywan` accepts up to **50 reference images**, **10 reference videos**, and **10 audio files** (@image1, @video1, @audio1) with resolutions up to **1080p** and clean watermark-free MP4 output.

### 5. Do I get charged if a generation fails or hits content moderation?
No. BeatAPI automatically refunds 100% of the task charge when a job ends in `failed` or `canceled` status, and every `POST` request includes an `Idempotency-Key` to prevent duplicate billing on network retries.

### 6. Do I need a local GPU with high VRAM to run these ComfyUI nodes?
No. All inference runs remotely on BeatAPI’s infrastructure. Your ComfyUI machine only converts input `IMAGE` tensors to PNG and uploads them to `POST /v1/files` using Python’s built-in `urllib.request` (zero extra HTTP dependencies).

## Running Tests

```bash
python3 -m unittest discover -s tests -v
```

Verifies node registration (`NODE_CLASS_MAPPINGS`), input schema integrity, URL extraction, and all workflow JSON files without making live network calls.

## Related BeatAPI Projects

- **HappyWan Overview Guide:** [beatapi.io/blog/what-is-happywan](https://beatapi.io/blog/what-is-happywan)
- **HappyWan Pricing Breakdown (5 Locales):** [beatapi.io/blog/happywan-api-pricing](https://beatapi.io/blog/happywan-api-pricing)
- **HappyWan vs Seedance 2.5 Comparison:** [beatapi.io/blog/happywan-vs-seedance-2-5](https://beatapi.io/blog/happywan-vs-seedance-2-5)
- **Live BeatAPI Model Page & Playground:** [beatapi.io/happywan-api](https://beatapi.io/happywan-api)
- **200+ HappyWan Prompts Gallery:** [beatapi.io/happywan-prompts](https://beatapi.io/happywan-prompts)
- **BeatAPI/awesome-happywan-prompts:** [github.com/BeatAPI/awesome-happywan-prompts](https://github.com/BeatAPI/awesome-happywan-prompts)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/happywan-mcp](https://github.com/BeatAPI/happywan-mcp)
- **n8n Community Node:** [BeatAPI/n8n-nodes-happywan](https://github.com/BeatAPI/n8n-nodes-happywan)
- **Python / Node.js / cURL Starter Kit:** [BeatAPI/happywan-api](https://github.com/BeatAPI/happywan-api)
- **BeatAPI CLI & Agent Skill:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).
