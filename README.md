<div align="center">

<img src="https://raw.githubusercontent.com/Studio1HQ/Studio1HQ/main/assets/banners/agents_with_kitops.webp" alt="AI Agents as ModelKits with KitOps: Package a model, an agent skill and an OpenCode config as one ModelKit" width="100%" />

<br />
<br />

# AI Agents as ModelKits with KitOps

### Package a model, an agent skill and an OpenCode config as one ModelKit

A notebook that packages Qwen3.5-9B with a PDF agent skill and OpenCode config as a ModelKit, pushes it to Jozu Hub and runs the model with a Jozu RIC.

<br />

[![Built by Studio1](https://img.shields.io/badge/Built_by_Studio1-f97316?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNjAgMTYwIiBmaWxsPSJub25lIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGNsaXAtcnVsZT0iZXZlbm9kZCIgZD0iTTAgMzVDMCAxNi42ODA3IDE0LjA3NDQgMS42NDg0NCAzMiAwLjEyNjk1M1YxNDFINTEuMDUyM0M1Mi40MzA4IDEzNy4zNDQgNTQuNzQ0NiAxMzMuNjg5IDU3Ljk5MzggMTMwLjAzM0M2MS4xNDQ2IDEyNi41MDggNjQuNjg5MiAxMjMuNDQgNjguNjI3NyAxMjAuODI5QzcyLjU2NjIgMTE4LjM0OSA3Ni4zNTY5IDExNi43ODIgODAgMTE2LjEyOVY4Ni43NTQ0Qzc1LjQ3MDggODcuOTI5MiA3MS4zODQ2IDg5LjY5MTkgNjcuNzQxNSA5Mi4wNDE1QzY0IDk0LjUyMjUgNjAuNzUwOCA5Ny40NiA1Ny45OTM4IDEwMC44NTRDNTYuNTM0NSAxMDIuNzIgNTUuMjU0NSAxMDQuNjU5IDU0LjE1MzkgMTA2LjY3MVYwSDEyNUMxNDQuMzMgMCAxNjAgMTUuNjY5OSAxNjAgMzVWMTI1QzE2MCAxNDQuMzMgMTQ0LjMzIDE2MCAxMjUgMTYwSDEyNFYxOEgxMDQuOTQ4QzEwMy41NjkgMjEuNjgxNiAxMDEuMjU1IDI1LjM2MjggOTguMDA2MiAyOS4wNDQ0Qzk0Ljg1NTQgMzIuNTk0MiA5MS4zMTA4IDM1LjY4NDEgODcuMzcyMyAzOC4zMTRDODMuNDMzOCA0MC44MTIgNzkuNjQzMSA0Mi4zODk2IDc2IDQzLjA0NzRWNzIuNjMwNEM4MC41MjkyIDcxLjQ0NzMgODQuNjE1NCA2OS42NzI0IDg4LjI1ODUgNjcuMzA1N0M5MiA2NC44MDc2IDk1LjI0OTIgNjEuODQ5MSA5OC4wMDYyIDU4LjQzMDdDOTkuNDY1NSA1Ni41NTEzIDEwMC43NDUgNTQuNTk4NiAxMDEuODQ2IDUyLjU3MjNWMTYwSDM1QzE1LjY3IDE2MCAwIDE0NC4zMyAwIDEyNVYzNVoiIGZpbGw9IiNmZmZmZmYiLz48L3N2Zz4K)](https://studio1hq.com)
[![Built with Jozu](https://img.shields.io/badge/Built_with_Jozu-141414?style=for-the-badge)](https://jozu.com)

[Jozu docs](https://jozu.com/docs) &nbsp;·&nbsp; [Jozu](https://jozu.com) &nbsp;·&nbsp; [KitOps](https://kitops.org) &nbsp;·&nbsp; [More examples](https://github.com/Studio1HQ) &nbsp;·&nbsp; [studio1hq.com](https://studio1hq.com)

</div>

<br />

## Overview

This repo accompanies the blog post "KitOps v1.12.0: Native Support for AI Agents". It contains a PDF agent skill, an OpenCode config, a sample registration form and the notebook (`main.ipynb`).

The notebook packages a quantized Qwen3.5-9B model together with the PDF skill (as `prompts`), `opencode.json` (as `code`) and the sample form (as `docs`) into one [KitOps](https://kitops.org) ModelKit. It pushes the ModelKit to [Jozu Hub](https://jozu.com) and runs the model with a Jozu Rapid Inference Container (RIC).

## Features

- **Agent in one artifact**: Model, skill, agent config and test document live in one versioned ModelKit.
- **PDF skill**: The `pdf/` folder has `SKILL.md`, `forms.md`, `reference.md` and scripts for extracting form fields, filling fillable fields, adding annotations and validating bounding boxes.
- **OpenCode config**: `opencode.json` declares the local model for the OpenCode coding agent.
- **Test input**: `registration_form.pdf` checks the agent's PDF form-filling ability.
- **Python Kitfile**: The `kitops` library builds the Kitfile (`prompts`, `code`, `docs`) and pushes it.
- **Jozu RIC**: The ModelKit is served as a `llama-cpp-cuda` container on port 8000.

## Tech stack

| Layer | Tool |
| --- | --- |
| Model | [Qwen3.5-9B GGUF (Q4_0)](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF) |
| Packaging | [KitOps](https://kitops.org) CLI and `kitops` Python library |
| Registry and runtime | [Jozu Hub](https://jozu.ml) and Jozu Rapid Inference Container |
| Agent | [OpenCode](https://opencode.ai) |
| Runtime | Python 3.11+, Docker, Jupyter |

## Getting started

### Prerequisites

- Python 3.11 or later and Jupyter
- Docker
- A Jozu Hub account at [jozu.ml](https://jozu.ml)
- Homebrew on Linux or macOS (the notebook installs it if missing)
- A machine with an NVIDIA GPU and the NVIDIA container toolkit for the `--gpus all` Docker command

### Installation

```bash
git clone https://github.com/Studio1HQ/agents_with_kitops.git
cd agents_with_kitops
brew tap kitops-ml/kitops
brew install kitops
pip install kitops huggingface_hub
```

### Environment variables

No environment variables. The notebook authenticates with the email and password of your Jozu Hub account and uses placeholders you replace.

| Placeholder | Description |
| --- | --- |
| `email-prefix-here` | The part of your Jozu Hub email before the `@` (for `jack123@gmail.com` use `jack123`). Keep tags lowercase. |
| `full-email-here`, `password-here` | Jozu Hub credentials passed to `UserCredentials` in the notebook. |

### Run

Log in to Jozu Hub in a terminal (you are prompted for email and password), then open the notebook:

```bash
kit login jozu.ml
jupyter notebook main.ipynb
```

Install OpenCode with `curl -fsSL https://opencode.ai/install | bash`, and start it with `opencode`.


## How it works

```text
pdf/                    PDF agent skill (SKILL.md, forms.md, reference.md, scripts/)
opencode.json           Local model declaration for OpenCode
registration_form.pdf   Sample form to fill
main.ipynb              Commands from the article
```

1. Download `Qwen3.5-9B-Q4_0.gguf` from `unsloth/Qwen3.5-9B-GGUF` into `./Qwen3.5-9B-Q4`.
2. Build the Kitfile: `model` is the GGUF, `prompts` points to `pdf`, `code` points to `opencode.json` and `docs` points to `registration_form.pdf`.
3. Push with `ModelKitManager` to `jozu.ml/email-prefix-here/qwen3.5-9b-q4_0-gguf:latest`.
4. Run the model:
   ```bash
   docker run -it --rm -p 8000:8000 --gpus all "jozu.ml/email-prefix-here/qwen3.5-9b-q4_0-gguf/llama-cpp-cuda:latest"
   ```
5. Start OpenCode and ask it to fill out `registration_form.pdf` using the PDF skill.

## Resources

- [Jozu documentation](https://jozu.com/docs): Jozu Hub and Rapid Inference Container guides.
- [Jozu](https://jozu.com): Product site.
- [KitOps documentation](https://kitops.org/docs/overview/): ModelKit and Kitfile reference.

- [OpenCode](https://opencode.ai): The coding agent used in the article.

<br />

---

<div align="center">

<a href="https://studio1hq.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Studio1HQ/website/main/brand/studio1-logo-on-dark.svg" />
    <img src="https://raw.githubusercontent.com/Studio1HQ/website/main/brand/studio1-logo-on-light.svg" alt="Studio1" width="160" />
  </picture>
</a>

Built by **[Studio1](https://studio1hq.com)**, the technical content and DevRel partner for devtool teams. Made with [Jozu](https://jozu.com).<br />
Browse more open-source examples at [github.com/Studio1HQ](https://github.com/Studio1HQ).

[![Website](https://img.shields.io/badge/studio1hq.com-0b0807?style=for-the-badge&logo=googlechrome&logoColor=white)](https://studio1hq.com)
[![Book a call](https://img.shields.io/badge/Book_a_strategy_call-f97316?style=for-the-badge&logo=googlecalendar&logoColor=white)](https://cal.com/studio1/collab)
[![X](https://img.shields.io/badge/%40Studio1HQ-141414?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Studio1HQ)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/studio1hq/)

<sub><a href="https://studio1hq.com">studio1hq.com</a> · Technical content, docs, video and DevRel for devtools</sub>

</div>
