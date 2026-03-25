# OpenCode + Ollama (Local Model)

How to install and configure [OpenCode](https://opencode.ai) to run fully offline using a local model via Ollama.

---

## What is OpenCode

OpenCode is an open-source terminal coding agent (TUI) written in Go. It reads your codebase, edits files, runs commands, and iterates — similar to Claude Code but supporting 75+ providers including local Ollama models.

Use it for complex multi-step tasks. For quick single commands, use the `ai` script instead.

---

## Requirements

- [Ollama](https://ollama.com) installed and running
- Qwen 2.5 3B (or any ollama model) pulled

```bash
ollama pull qwen2.5:3b
```

---

## Install OpenCode

```bash
curl -fsSL https://opencode.ai/install | sh
```

Installs to `~/.opencode/bin/opencode`.

Add to PATH permanently:

**fish:**
```fish
fish_add_path ~/.opencode/bin
```

**bash / zsh:**
```bash
echo 'export PATH="$HOME/.opencode/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

Verify:
```bash
opencode --version
```

---

## Configure Local Ollama Model

Create `~/.config/opencode/config.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen2.5:3b",
  "autoshare": false,
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "qwen2.5:3b": {
          "name": "Qwen 2.5 3B"
        }
      }
    }
  }
}
```

> **Note:** The key is `"provider"` (singular), not `"providers"`. OpenCode 1.3.2 changed the schema — using `"providers"` will throw a config validation error.

To add more models, extend the `"models"` block:

```json
"models": {
  "qwen2.5:3b": { "name": "Qwen 2.5 3B" },
  "qwen2.5:7b": { "name": "Qwen 2.5 7B" }
}
```

---

## Start Ollama (if not running)

```bash
ollama serve
```

---

## Usage

```bash
# Open interactive TUI in current project
cd ~/your-project
opencode

# Run a single prompt non-interactively
opencode run "refactor the user domain to follow hexagonal architecture"
opencode run "add table-driven tests for all functions in internal/domain"
opencode run "write a Dockerfile for this Go project using multi-stage build"
```

Inside the TUI:
- Type your instruction and press Enter
- OpenCode reads your files, proposes changes, asks confirmation
- Navigate with arrow keys, accept/reject with prompts

---

## Recommended Models for Agentic Tasks

| Model | Size | Notes |
|---|---|---|
| `qwen2.5:3b` | 1.9 GB | Fast, good for simple tasks |
| `qwen2.5:7b` | 4.7 GB | Better multi-step reasoning — recommended for OpenCode |
| `qwen2.5-coder:7b` | 4.7 GB | Best for code-heavy tasks |

For agentic work (multi-file edits, reasoning chains), 7B gives noticeably better results than 3B.

---

## OpenCode vs `ai` script

| | `ai` script | OpenCode |
|---|---|---|
| Quick single command | ✅ Fast | ❌ Opens full TUI |
| Multi-step tasks | ❌ | ✅ |
| Read and edit files | ❌ | ✅ |
| Persistent session | ❌ | ✅ SQLite |
| LSP integration | ❌ | ✅ |
| Local model (Ollama) | ✅ | ✅ |
| No internet required | ✅ | ✅ |

They complement each other — use `ai` for fast one-liners, OpenCode for coding sessions.

---

## Tested on

- CachyOS (Arch-based Linux)
- Intel i5-1145G7, 16 GB RAM, Intel Iris Xe
- OpenCode 1.3.2, Ollama 0.18.1, Qwen 2.5 3B
