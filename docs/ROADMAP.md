# Zuki Production Roadmap

## Purpose

Zuki is an AI-powered, cross-platform Clipboard Manager for text, images, and video.

This roadmap explains how the repository should move from governance-only documentation to a production-ready product.

The core workflow is:

```text
Capture -> Find -> Inspect -> Transform -> Paste -> Reuse
```

The repository currently assumes no application code exists.

This document describes direction. It does not mark any feature as built.

---

# 1. Product Direction

Zuki helps users reuse clipboard history without losing control of sensitive clipboard contents.

The first implementation target is text clipboard history.

Image and video support remain part of the product scope, but video support does not block the first Minimum Viable Product (MVP).

Clipboard capture is local by default.

AI features are opt-in. Users explicitly choose which clipboard content is sent to an AI model.

Original clipboard content and AI-derived content must remain distinguishable.

Search is a primary workflow.

---

# 2. Roadmap Milestones

## Minimum Viable Product

Purpose:

Prove the local clipboard loop with text content.

User-visible outcome:

Users can capture copied text, find it later, preview it, and paste or reuse it.

Required loop:

```text
capture text -> store locally -> search -> preview -> paste/reuse
```

Engineering outcome:

The application has the first working version of the authority path:

```text
UI -> Tauri Commands -> Services -> Repositories -> Storage
```

Required constraints:

* Clipboard content is treated as sensitive.
* Clipboard items are validated for supported type, size, structure, and storage safety before persistence.
* Validation does not semantically approve arbitrary clipboard content.
* Clipboard content does not appear in logs, traces, audit records, telemetry, crash reports, panic output, or debug dumps.
* Search remains local, typed, bounded, and governed by the same clipboard-content privacy rules.
* Paste and reuse require user action.

Non-goals:

* Image capture.
* Video capture.
* External AI processing.
* Sync.
* Plugin architecture.

---

## Beta

Purpose:

Expand workflow coverage while preserving the local-first trust model.

User-visible outcome:

Users can organize clipboard history with tags, favorites, metadata, and image previews.

AI actions have clear approval and provenance in the interface.

Engineering outcome:

The system supports richer metadata, image clipboard items, and explicit AI approval flows without weakening storage, logging, or IPC boundaries.

Required constraints:

* AI approval is tied to a specific operation and clipboard item or item set.
* Each AI action shows what item is being processed, what will be sent, where it will be sent, and what result was produced.
* AI approval and provenance records store operational facts only.
* AI-derived content is stored separately from original clipboard content.
* Image content uses bounded processing.
* User-facing AI state is visible before and after processing.

Non-goals:

* Making AI processing automatic.
* Making sync part of the core workflow.
* Treating video support as a release blocker for beta.

---

## Production-Ready

Purpose:

Prepare Zuki for broad use across supported desktop platforms.

User-visible outcome:

Users can rely on local capture, search, preview, paste, reuse, AI provenance, privacy controls, and recovery behavior.

Engineering outcome:

The product has hardened privacy controls, startup reconciliation, security tests, packaging, cross-platform release paths, and accurate user, operator, and developer documentation.

Required constraints:

* Recovery handles interrupted captures, indexing, media promotion, and AI processing records.
* External-send visibility is clear whenever content leaves the local device.
* AI provenance is visible for derived content.
* Packaging is validated on supported platforms.
* Security tests cover privacy, logging, IPC, storage, and AI boundary behavior.

Non-goals:

* Sync as a production blocker.
* Plugin architecture as a production blocker.
* Local model support as a production blocker.

---

## Post-Production

Purpose:

Explore capabilities that should not delay the local-first clipboard manager.

Possible directions:

* Local model support.
* Advanced media extraction.
* Team policy profiles.
* Sync.
* Plugin architecture.

These directions are post-production possibilities. They are not MVP, beta, or production-ready blockers.

Required constraints:

* New external transfer paths require architectural review.
* New AI processing paths require explicit approval and provenance.
* New sync behavior requires an Architectural Decision Record (ADR).
* New plugin behavior must not bypass the authority path.

Non-goals:

* Weakening local capture defaults.
* Treating external services as trusted.
* Allowing background disclosure of clipboard contents.

---

# 3. Roadmap Guardrails

Every roadmap item must preserve:

* The authority path from UI to storage.
* Typed IPC boundaries.
* Service-owned business validation.
* Repository-owned persistence.
* Local-first capture.
* Explicit AI approval.
* Separation between original and AI-derived content.
* Search as a primary workflow.

Roadmap items that introduce new trust boundaries, AI processing paths, media processing paths, external transfer paths, sync behavior, or architectural layers require an ADR.
