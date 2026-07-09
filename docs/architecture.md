# Kernel MVP Architecture

## Core
- Orchestrator: receives a user prompt and coordinates execution.
- Provider Interface: common contract for all AI providers.
- Providers: ChatGPT, Gemini (later Claude, Ollama, etc.).
- Consensus Engine: compares responses and produces one final answer.
- Memory: stores conversation history.

## Flow
User -> Orchestrator -> Providers (parallel) -> Consensus -> Final Response

## Design Principles
- Provider agnostic
- Local-first
- Open source friendly
- Simple before scalable
