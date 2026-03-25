# ai-terminal

A minimal local terminal agent powered by [Ollama](https://ollama.com) and **Qwen 2.5 3B**.

Natural language → shell command → confirmation → execution. Fully local, no internet required, no data leaves your machine.

```
$ ai "list all stopped docker containers"
Asking Qwen...
Command: docker ps -a --filter status=exited
Execute? [y/N]: y

$ ai "what does errors.As do in Go"
errors.As finds the first error in the chain that matches the target type
and sets the target pointer to it — use it instead of type assertions on wrapped errors.
```

---

## Requirements

- Python 3.8+
- [Ollama](https://ollama.com) installed and running
- Qwen 2.5 3B model pulled

---

## Installation

### 1. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### 2. Pull the model

```bash
ollama pull qwen2.5:3b
```

### 3. Clone and install

```bash
git clone https://github.com/sazardev/ai-terminal
cd ai-terminal
cp ai ~/.local/bin/ai
chmod +x ~/.local/bin/ai
```

Make sure `~/.local/bin` is in your PATH.

**bash / zsh:**
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

**fish:**
```fish
fish_add_path ~/.local/bin
```

### 4. Start Ollama (if not running)

```bash
ollama serve
```

---

## Usage

```bash
# Questions — answered concisely
ai "how do I limit memory for a docker container"
ai "what is the difference between a port and an adapter in hexagonal architecture"
ai "how does context cancellation work in Go"

# Actions — shows command, asks confirmation before executing
ai "move all .png files from Downloads to Pictures"
ai "find files larger than 500MB in home"
ai "list open ports"
ai "remove stopped docker containers"
ai "scaffold a new Go module with hexagonal layout"
ai "show disk usage by folder in current directory"
```

For actions, the agent always prompts:
```
Execute? [y/N]:
```
It never runs anything without your explicit confirmation.

---

## Agent Context Files

The agent loads expertise context from `.agent/` at startup. You can edit these files to tune behavior without touching the script.

```
.agent/
  AGENT.md    # Identity, expertise domains, behavior rules
  SKILLS.md   # Command patterns and domain knowledge snippets
```

### AGENT.md

Defines who the agent is and how it behaves. Covers:
- Linux & CLI (bash, fish, systemctl, docker, networking)
- Go (idiomatic patterns, gRPC, concurrency, testing)
- Architecture (DDD, Hexagonal, TDD)
- Neovim (lua config, LSP, plugins)
- Behavior rules (when to act vs explain, no fluff)

### SKILLS.md

Pre-loaded patterns the agent applies directly:
- Go project scaffolding (hexagonal layout)
- gRPC workflow with `buf` / `protoc`
- Docker multi-stage build patterns
- Neovim config locations
- Linux diagnostics commands
- Git workflows
- TDD cycle in Go (table-driven tests skeleton)

To add your own skills, append new sections to either file. The agent picks them up automatically on the next run.

---

## Configuration

Edit the top of the `ai` script to change model or Ollama URL:

```python
OLLAMA_URL = "http://localhost:11434/api/chat"
MODEL = "qwen2.5:3b"  # swap for any ollama model e.g. qwen2.5:7b
```

Recommended alternatives:

| Model | Size | Notes |
|---|---|---|
| `qwen2.5:3b` | 1.9 GB | Default, fast, good for most tasks |
| `qwen2.5:7b` | 4.7 GB | Better multi-step reasoning, needs ~6 GB free RAM |
| `phi4-mini` | 2.5 GB | Great for Q&A and technical questions |

---

## How it works

```
you → ai "instruction"
        ↓
      Loads .agent/AGENT.md + .agent/SKILLS.md into system prompt
        ↓
      POST http://localhost:11434/api/chat  (fully local)
      model: qwen2.5:3b
        ↓
      Qwen generates a bash command or a concise answer
        ↓
      Script detects if response is a command or plain text
        ↓
      [command] shows it → you confirm y/N → subprocess executes
      [answer]  prints it directly
```

No external API calls. Everything runs on `localhost:11434` via Ollama.

---

## Tested on

- CachyOS (Arch-based Linux)
- Intel i5-1145G7, 16 GB RAM, Intel Iris Xe (no dedicated GPU)
- Python 3.14, Ollama 0.18.1, Qwen 2.5 3B
