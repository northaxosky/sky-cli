# Sky CLI

Personal Claude Code-style CLI written in Rust. LLM-powered coding assistant with tool calling and an agent loop.

Started from CodeCrafters' "Build Your Own Claude Code" challenge as a learning scaffold; extending beyond the challenge spec with personal additions.

## Build & run

```sh
./your_program.sh -p "your prompt here"
```

Requires `OPENROUTER_API_KEY` in env. Optionally `OPENROUTER_BASE_URL` (defaults to `https://openrouter.ai/api/v1`).

## CodeCrafters submission

```sh
codecrafters submit
```

Server-side compile/run hooks live in `.codecrafters/`.
