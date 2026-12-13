# OrCon

**OrCon — Orchestrator Constructor: a portable little admin tool for any rig.** Any Ollama install, or any OpenAI-compatible local LLM endpoint (LM Studio, llama.cpp server, vLLM, hosted APIs). One Rust binary, almost no dependencies.

Detect your rig, see its health honestly, and chat with whatever models it finds — from the terminal, or from its own localhost dashboard.

## Quick deploy

```sh
cargo build --release
./target/release/orcon init     # probe endpoints, write ~/.orcon/config.json, pick a default model
./target/release/orcon doctor   # endpoint health + legacy ~/tools audit
./target/release/orcon models
./target/release/orcon chat
./target/release/orcon serve    # dashboard + API on http://127.0.0.1:8788
```

Full details: https://github.com/AiGigsme/orcon (README.md, docs/AUDIT.md)
Welcome to the orcon wiki!
