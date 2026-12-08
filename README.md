# HappyWan ComfyUI Custom Nodes (by BeatAPI)

[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/happywan-api)
[![ComfyUI Custom Nodes](https://img.shields.io/badge/ComfyUI-Custom%20Nodes-10b981?style=flat-square)](https://github.com/BeatAPI/happywan-comfyui)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)


Run **BeatAPI's HappyWan workflow** (`happywan`) inside ComfyUI with zero local GPU VRAM requirements. Local `IMAGE` tensors are uploaded automatically through BeatAPI `POST /v1/files`.

## Installation

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/BeatAPI/happywan-comfyui.git
cd happywan-comfyui
pip install -r requirements.txt
```

Set `BEATAPI_API_KEY` in your environment (or paste your key directly into the node's `api_key` field). Create a key at [beatapi.io/dashboard/api-keys](https://beatapi.io/dashboard/api-keys).

## Verified Live BeatAPI Pricing

| Tier | BeatAPI Rate | Notes |
| --- | --- | --- |
| `480p` | **$0.0353** / second | $0.2824 per 8s clip (20% off Alibaba list) |
| `720p` | **$0.0706** / second | $0.5648 per 8s clip (20% off Alibaba list) |
| `1080p` | **$0.1412** / second | $1.1296 per 8s clip (20% off Alibaba list) |

## Related BeatAPI Projects

- **Live BeatAPI Model Page:** [beatapi.io/happywan-api](https://beatapi.io/happywan-api)
- **150+ HappyWan Prompts Gallery:** [beatapi.io/happywan-prompts](https://beatapi.io/happywan-prompts)
- **BeatAPI/awesome-happywan-prompts:** [github.com/BeatAPI/awesome-happywan-prompts](https://github.com/BeatAPI/awesome-happywan-prompts)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/happywan-mcp](https://github.com/BeatAPI/happywan-mcp)
- **n8n Community Node:** [BeatAPI/n8n-nodes-happywan](https://github.com/BeatAPI/n8n-nodes-happywan)
- **Python / Node / cURL Starter Kit:** [BeatAPI/happywan-api](https://github.com/BeatAPI/happywan-api)
- **BeatAPI CLI & SDK:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).
