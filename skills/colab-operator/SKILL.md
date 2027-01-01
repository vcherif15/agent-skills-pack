---
name: colab-operator
description: Use a free Google Colab GPU (T4 16 GB) from the terminal or from an agent: official Colab CLI, Colab MCP server, and recipes for long-running jobs, checkpointing and file transfer.
---

# Colab GPU operator

Google gives free T4 16 GB sessions on Colab (about 12 h max per session, unpublished daily quotas, no GPU guarantee). Use it for render/ML jobs that need a GPU.

## Routes

1. **Official CLI** — https://github.com/googlecolab/google-colab-cli : install, authenticate with a Google account, create and attach a VM, run commands non-interactively.
2. **Colab MCP server** — `https://colaboratory.googleapis.com/mcp` : add it as an MCP server in the agent; it can create notebooks, run cells and read results.
3. **Notebook recipe (any agent)** — a Colab notebook with `!pip install -r requirements.txt`, a cell per stage, and `gdown`/Drive for inputs and outputs.

## Practical rules

- Keep the job shorter than the session: checkpoint every few minutes (`torch.save`, or write intermediate frames), so a disconnect does not cost the whole run.
- Mount Drive with `from google.colab import drive; drive.mount('/content/drive')` to move files in and out (16 GB GPU box, but Drive space is larger).
- Install ffmpeg once per session: `!apt-get -qq install -y ffmpeg`.
- Downloads to your PC: zip the results with `shutil.make_archive` and copy via Drive or a temporary upload service you trust.
- Never put API keys in the notebook; use Colab secrets (`userdata.get`).
- Tell the user plainly that GPU availability is not guaranteed and that Colab may require a captcha on login.
