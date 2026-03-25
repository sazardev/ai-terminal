# ai-terminal

A minimal local terminal agent powered by [Ollama](https://ollama.com) and **Qwen 2.5 3B**.

Natural language → shell command → confirmation → execution. Fully local, no internet required, no data leaves your machine.

```
$ ai "list all stopped docker containers"
Asking Qwen...
Command: docker ps -a --filter status=exited
Execute? [y/N]: y
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS
...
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

### 3. Install the `ai` command

```bash
# Copy to your local bin
cp ai ~/.local/bin/ai
chmod +x ~/.local/bin/ai
```

Make sure `~/.local/bin` is in your PATH.

**bash / zsh:**
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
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
# Ask a question
ai "how do I limit memory for a docker container"

# Perform an action (shows command + asks confirmation before executing)
ai "move all .png files from Downloads to Pictures"
ai "find files larger than 500MB in home"
ai "list open ports"
ai "remove stopped docker containers"
ai "show disk usage by folder in current directory"
```

For actions, the agent always shows the generated command and prompts:
```
Execute? [y/N]:
```
It never runs anything without your explicit confirmation.

---

## How it works

```
you → ai "instruction"
        ↓
      POST http://localhost:11434/api/chat
      model: qwen2.5:3b
        ↓
      Qwen generates a bash command
        ↓
      Script detects if response is a command or plain answer
        ↓
      Shows command → you confirm → subprocess executes
```

No external API calls. Everything runs on `localhost:11434` via Ollama.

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
| `qwen2.5:3b` | 1.9 GB | Default, fast, good for simple tasks |
| `qwen2.5:7b` | 4.7 GB | Better reasoning, needs ~6 GB free RAM |
| `phi4-mini` | 2.5 GB | Great for Q&A and technical questions |

---

## Tested on

- CachyOS (Arch-based Linux)
- Intel i5-1145G7, 16 GB RAM, Intel Iris Xe (no dedicated GPU)
- Python 3.14, Ollama 0.18.1
