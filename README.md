# rt-translator-desktop

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Rust](https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust&logoColor=white)
![Tauri v2](https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

Offline desktop application for real-time multilingual meeting speech-to-text, floating caption overlay, SQLite transcript persistence, and local AI translation powered by **Whisper.cpp** + **Ollama** inside a **Tauri v2** shell.

<p align="center">
  <img src="assets/quickstart-demo.svg" alt="rt-translator-desktop Quickstart Demo" width="840" />
</p>

**One-line Quickstart:** `git clone https://github.com/tranhoangtu-it/rt-translator-desktop.git && cd rt-translator-desktop && npm install && npm run tauri dev`

## Architecture

```
System / Mic Audio (Rust cpal capture + resampler)
   │
   ▼
Local Whisper.cpp STT (src-tauri/src/stt)
   │
   ├──► Floating Overlay Window (overlay.html)
   ├──► Ollama Local Translation (src-tauri/src/translation)
   └──► SQLite Transcripts & Notes (tauri-plugin-sql)
```

## Features

- Real-time speech-to-text with Whisper.cpp
- Multilingual translation via Ollama LLM
- Live transparent caption overlay during meetings (`overlay.html`)
- Transcript and meeting memo export (Text / Markdown)
- Offline SQLite storage for transcripts and notes
- 100% offline — zero audio or text leaves your machine

## Tech Stack

- **Desktop**: Tauri (Rust backend)
- **Frontend**: React + TypeScript
- **Speech-to-Text**: Whisper.cpp (local)
- **Translation**: Ollama LLM (local)

## Prerequisites

- [Whisper.cpp](https://github.com/ggerganov/whisper.cpp) installed
- [Ollama](https://ollama.ai) with a translation-capable model

## Getting Started

```bash
npm install
npm run tauri dev
```

### Build

```bash
npm run tauri build
```

## License

See [LICENSE](./LICENSE) for details.
