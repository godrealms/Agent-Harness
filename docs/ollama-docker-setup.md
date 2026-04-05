# Ollama Docker Setup Guide

## Quick Start

```bash
docker run -d \
  --name ollama \
  --restart always \
  -p 11434:11434 \
  -v ollama_data:/root/.ollama \
  --gpus all \
  ollama/ollama
```

## Troubleshooting: Port 11434 Already in Use

If you see:
```
docker: Error response from daemon: failed to bind host port 0.0.0.0:11434/tcp: address already in use
```

### Step 1: Find what's using the port

```bash
sudo lsof -i :11434
# or
sudo ss -tlnp | grep 11434
```

### Step 2: Resolve the conflict

**If an existing ollama container is running:**
```bash
docker stop ollama && docker rm ollama
```
Then re-run the `docker run` command above.

**If ollama is running as a system service (non-Docker):**
```bash
sudo systemctl stop ollama
sudo systemctl disable ollama  # optional: prevent it from starting on boot
```

**If another process is using the port**, either stop that process or map to a different host port:
```bash
docker run -d \
  --name ollama \
  --restart always \
  -p 11435:11434 \
  -v ollama_data:/root/.ollama \
  --gpus all \
  ollama/ollama
```
Then access ollama at `http://localhost:11435`.
