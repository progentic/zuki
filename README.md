<div align="center">

# Zuki

AI-powered, cross-platform Clipboard Manager for text, images, and video.

[![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Tauri](https://img.shields.io/badge/Tauri-24C8DB?logo=tauri&logoColor=white)](https://tauri.app/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Local First](https://img.shields.io/badge/Local--First-2E7D32)](https://www.inkandswitch.com/local-first/)

</div>

## Purpose

Zuki helps users capture, search, filter, inspect, transform, paste, and reuse clipboard history while keeping clipboard capture local by default.

AI features are opt-in. Users choose what clipboard content is sent to an AI model, and original clipboard content remains distinguishable from AI-derived content.

The project is governed by the standards in [`docs/`](docs/). Read those documents before adding source code or changing system structure.

## Architecture

All application authority follows one path:

```text
UI -> Tauri Commands -> Services -> Repositories -> Storage
```

No layer may bypass another layer.

## Repository Status

This repository is currently in its foundation phase.

The documentation standards exist first so implementation work starts from explicit governance instead of accidental structure.
