# Claude Code with Ollama

Claude Code dev container that uses local Ollama LLM server.

## Run with model

```
claude --model qwen3-coder:30b
```

## Test Ollama connection from container

```
curl http://host.docker.internal:11434/api/generate \
  -d '{
    "model": "qwen3-coder:30b",
    "prompt": "Write a hello world in C",
    "stream": false
  }'
```

## Point to different Ollama server

```
ANTHROPIC_AUTH_TOKEN=ollama ANTHROPIC_BASE_URL=http://192.168.0.100:11434 ANTHROPIC_API_KEY="" claude --model qwen3-coder:30b
```
