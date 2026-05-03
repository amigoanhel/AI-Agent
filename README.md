
# AI-Agent
Autonomous AI assistant with support for local and cloud LLM models
<div align="center">
# AI Agent v2.8.5
### Autonomous AI Assistant with Support for Local and Cloud LLM Models

[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Ollama](https://img.shields.io/badge/Ollama-Compatible-000?logo=ollama&logoColor=white)](https://ollama.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[About the Project](#-about-the-project) &bull;
[Features](#-features) &bull;
[Quick Installation](#-quick-installation) &bull;
[Model Configuration](#-model-configuration) &bull;
[Screenshots](#-screenshots) &bull;
[Support](#-support-and-donation)
<img src="https://wavlink.ru/IMAGE_569.png" alt="AI Agent Screenshot 1" width="700"/>

---
**AI Agent** is a fully autonomous AI assistant that runs on your computer via Docker. It can execute code, manage files, run programs, search the internet, connect via SSH, and much more — all through a natural language interface.
</div>

---

## About the Project

**AI Agent** is not just a chat. It is a full-fledged autonomous AI agent that:

- **Executes code** (Python, Node.js, Go) in an isolated Docker environment
- **Manages your system** — terminal, files, applications
- **Searches the internet** via built-in SearXNG and Playwright browser
- **Works with cryptocurrencies** — analysis, portfolio tracking, monitoring
- **Remembers** important information between sessions (persistent memory)
- **Plans and executes** complex multi-step tasks
- **Conducts interviews** as an interactive interviewer
- **Speaks and listens** — voice input and text-to-speech (TTS)

Everything works **locally** by default — your data never leaves your computer (unless you connect cloud models).

## Architecture
```
┌─────────────────────────────────────────────────────────┐
│                    Docker Compose                       │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │   AI Agent   │  │  Processor   │  │   SearXNG     │  │
│  │   Next.js    │──│   Python     │  │   Search      │  │
│  │   :3000      │  │   :8000      │  │   :8080       │  │
│  └──────┬───────┘  └──────────────┘  └───────────────┘  │
│         │                                               │
│  ┌──────▼───────┐  ┌──────────────┐                     │
│  │   SQLite     │  │  Host Agent  │                     │
│  │   (DB)       │  │  :9000       │◄── Host-PC          │
│  └──────────────┘  └──────────────┘                     │
│                                                         │
└──────────────────────┬──────────────────────────────────┘
                       │ host.docker.internal
              ┌────────▼────────┐
              │     Ollama      │
              │   :11434        │
              └────────┬────────┘
                       │
              ┌────────▼────────┐
              │  Claude API     │
              │  OpenAI / Groq  │
              │  Anthropic etc  │
              └─────────────────┘
```

## Features

### 🧠 AI Models
- **Local models** via Ollama (Llama, Qwen, Mistral, DeepSeek и др.)
- **Cloud models**: OpenAI GPT-4o, Anthropic Claude, Groq, DeepSeek, OpenRouter
- **Smart Routing**: automatic model selection based on task complexity
- **Modes**: Local-only / Cloud-only / Both
- **Strategies**: smart, local-first, cloud-first, complexity-based

### 🛠️ Agent Tools
| Tool                        | Description |
|-----------------------------|-----------|
| `execute_code`              | Execute Python code (with pandas, matplotlib, scikit-learn, etc.) |
| `execute_powershell`        | Run terminal commands on the host (Bash/PowerShell) |
| `web_search`                | Internet search via SearXNG |
| `browse_web`                | Full browser with page reading and screenshots |
| `save_memory`               | Persistent memory between conversations |
| `run_app`                   | Launch applications on the host machine |
| `ssh_connect`               | SSH connection to remote servers |
| `search_files`              | Search files on your computer |
| `create_zip` / `extract_zip` | Work with ZIP archives |
| `save_file_locally`         | Save files directly to host disk |
| `crypto_analysis`           | Cryptocurrency analysis |
| `run_sandbox`               | Isolated Docker sandbox for code execution |

### 🎙️ Voice Mode
- Voice input (Web Speech API)
- Text-to-Speech — the agent speaks its answers
- Intercom mode: talk → agent replies by voice

*(Остальные разделы — Crypto, Interview Mode, Agent Cycle — переведены аналогично оригиналу)*

---
Support and Donation
This project is developed with love and enthusiasm. If AI Agent has become useful to you and you want to support its development and testing on more powerful models, you can make a donation 💛
💰 Donation Methods

🌐 TON (Toncoin)

Wallet address:textUQC4TMAwvLE6UzUKAysKrLyEoaC5xMvQ9vc1Bb3z1f2zMdEq

📱 Telegram

@amigoanhel — write me directly


Why support the project?
Your donations help:

Test more powerful and "smarter" models
Improve stability and add new features
Cover server and development costs

Even a small amount is a big help and motivation to continue development.
----

## Quick Installation

### Requirements
- Windows 10/11 or Linux (Ubuntu 20.04+, Debian 11+)
- Docker Desktop / Docker Engine + Docker Compose
- Ollama (for local models)
- Minimum: 8 GB RAM, 4+ CPU cores
- Recommended: 16 GB RAM + GPU

### Step 1: Install Ollama
```bash
# Linux
curl -fsSL https://ollama.com/install.sh | sh

Step 2: Clone and Run
git clone https://github.com/amigoanhel/AI-Agent.git
cd AI-Agent

# Windows
start.bat

# Linux
chmod +x linux/start.sh
./linux/start.sh
