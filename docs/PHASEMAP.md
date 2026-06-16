# Zuki Production Phase Map

## Purpose

This phase map defines the ordered implementation path for Zuki.

Zuki is an AI-powered, cross-platform Clipboard Manager for text, images, and video.

The core workflow is:

```text
Capture -> Find -> Inspect -> Transform -> Paste -> Reuse
```

This document assumes no application code exists yet.

It describes build order and validation gates. It does not mark any feature as built.

---

# Phase 0: Governance Foundation

## Purpose

Establish repository rules before implementation starts.

## User-visible outcome

Users and contributors can understand what Zuki is, how clipboard privacy works, and why AI processing requires approval.

## Engineering outcome

The repository has governance, architecture, coding, documentation, UI, roadmap, and phase guidance.

## Required invariants

* Zuki remains a Clipboard Manager.
* Clipboard capture is local by default.
* AI features are opt-in.
* The constitutional hierarchy remains unchanged.

## Validation gates

* Governance documents describe the product identity.
* Architecture documents preserve the approved authority path.
* Documentation avoids unsupported implementation status.

## Non-goals

* Application code.
* Tauri scaffold.
* Database schema.
* CI setup.

## Exit criteria

The repository has enough planning detail to begin scaffolding without inventing architecture during implementation.

---

# Phase 1: Project Scaffold

## Purpose

Create only the project shell and authority-path structure needed to build Zuki later.

## User-visible outcome

Users can launch a placeholder application that clearly identifies Zuki as a clipboard manager.

## Engineering outcome

The project has Tauri, Rust, TypeScript, and frontend structure aligned to the authority path, but no product workflow implementation.

## Required invariants

* Frontend code owns rendering, navigation, interaction, and presentation only.
* Rust owns authority, validation, storage, AI boundary enforcement, and system integration.
* IPC contracts use explicit typed request and response structures.

## Validation gates

* Scaffold builds locally.
* Layer directories match the approved architecture.
* No SQL, filesystem access, or authorization logic exists in the frontend.
* No capture, storage, search, preview, paste, reuse, or AI workflow is implemented in this phase.

## Non-goals

* Clipboard capture.
* Storage implementation.
* Search.
* AI processing.

## Exit criteria

The project can run as a structured shell ready for local clipboard capture work, with no product workflow marked complete.

---

# Phase 2: Local Clipboard Capture

## Purpose

Implement local text clipboard capture as the first product workflow.

## User-visible outcome

Users can copy text and see that Zuki captured a local clipboard item.

## Engineering outcome

Rust captures text clipboard contents through a controlled capture adapter.

Clipboard items are validated for supported type, size, structure, and storage safety before persistence.

Validation does not semantically approve arbitrary clipboard content.

## Required invariants

* Text clipboard support is the first implementation target.
* Clipboard content is sensitive.
* Clipboard content is untrusted input.
* Clipboard contents do not appear in logs, traces, audit records, telemetry, crash reports, panic output, or debug dumps.

## Validation gates

* Capture works without external transfer.
* Typed command Data Transfer Objects (DTOs) protect the IPC boundary.
* Service-owned validation checks supported type, size, structure, and storage safety before persistence.
* Logs and errors contain identifiers and operational facts only.

## Non-goals

* Image capture.
* Video capture.
* AI actions.
* Search ranking.

## Exit criteria

Text clipboard items can enter the application through the approved capture path and remain local.

---

# Phase 3: Local Storage and Search

## Purpose

Store captured text locally and make search the primary retrieval workflow.

## User-visible outcome

Users can search clipboard history and find previously copied text.

## Engineering outcome

Repositories own persistence, storage details remain isolated, and local search works without exposing raw content through unrelated layers.

Search indexes remain local, typed, bounded, and governed by the same clipboard-content privacy rules.

## Required invariants

* Raw SQL belongs only in repositories.
* Services do not depend on SQLite-specific logic.
* Search remains local, typed, bounded, and governed by the same clipboard-content privacy rules.
* Search indexes do not become uncontrolled duplicate stores of raw clipboard content.
* Clipboard contents are not logged or audited as raw content.

## Validation gates

* Repository tests cover write and read behavior.
* Search returns typed summaries.
* Search index writes follow repository-owned persistence paths.
* Search index records avoid uncontrolled raw clipboard duplication.
* Frontend search uses commands rather than direct storage access.
* Database writes use migrations and transactions.

## Non-goals

* AI search.
* External indexing.
* Sync.
* Media extraction.

## Exit criteria

Users can complete the local path from text capture to local search result.

---

# Phase 4: Preview and Metadata

## Purpose

Help users inspect captured clipboard items safely.

## User-visible outcome

Users can preview text items and understand when they were captured, what type they are, and what metadata exists.

## Engineering outcome

The model separates sensitive content from operational metadata and exposes previews through typed, policy-checked service paths.

## Required invariants

* Clipboard content crosses the IPC boundary only when required for display, preview, paste, or user-approved transformation.
* Operational metadata does not contain raw clipboard content.
* Original content remains distinguishable from derived content.

## Validation gates

* Preview commands return typed responses.
* Metadata can be displayed without leaking raw content into logs or audit records.
* Empty, loading, and error states are visible.

## Non-goals

* AI summaries.
* Image preview.
* Video preview.
* External processing.

## Exit criteria

Users can inspect text clipboard history without weakening privacy or authority boundaries.

---

# Phase 5: Paste and Reuse Workflow

## Purpose

Close the first clipboard loop by allowing users to reuse stored text.

## User-visible outcome

Users can select a clipboard item and paste or reuse it through an explicit action.

## Engineering outcome

Reuse flows through command, service authorization, repository read, content decode, and paste preparation.

## Required invariants

* Pasting is user-directed.
* Zuki does not execute clipboard contents.
* Zuki does not paste without explicit user action.
* Rust owns paste preparation and system integration.

## Validation gates

* Paste commands require an opaque clipboard item identifier.
* Service authorization occurs before content read.
* Clipboard content is not included in errors or logs.
* UI actions are located near the clipboard item they affect.

## Non-goals

* Automatic paste.
* Command execution from clipboard contents.
* AI rewrite.
* Media paste.

## Exit criteria

Users can complete the MVP loop: capture text, store locally, search, preview, and paste or reuse.

---

# Phase 6: AI-Assisted Actions

## Purpose

Add opt-in AI assistance for selected clipboard items.

## User-visible outcome

Users can approve an AI action for a specific clipboard item or item set and review the derived result before using it.

Each AI action shows what item is being processed, what will be sent, where it will be sent, and what result was produced.

## Engineering outcome

AI policy checks, prompt construction, provider boundaries, result validation, provenance, and derived metadata storage live inside approved Rust service paths.

## Required invariants

* AI features are opt-in.
* Users explicitly approve content before it is sent to an AI model.
* Prompt payloads are not logged.
* AI-derived content remains separate from original clipboard content.
* External-send visibility is clear.
* AI approval and provenance records store operational facts only.

## Validation gates

* Approval is tied to a specific operation and target item or item set.
* AI provenance is visible in the UI.
* AI approval and provenance records include item identifier, operation, provider, timestamp, approval result, external-send result, and derived result identifier.
* AI approval and provenance records exclude clipboard contents, previews, prompt payloads, AI responses containing sensitive source content, extracted secrets, and transformed source text.
* Audit records store operational facts only.
* Tests cover denial paths when approval is missing.

## Non-goals

* AI processing without explicit user approval.
* Automatic external transmission.
* Replacing original clipboard content by default.
* Local model support.

## Exit criteria

AI-assisted summarize, classify, tag, rewrite, or extraction workflows can run only after explicit approval and produce reviewable derived content.

---

# Phase 7: Media Clipboard Support

## Purpose

Extend clipboard support beyond text while preserving bounded processing and local-first capture.

## User-visible outcome

Users can capture and preview image clipboard items. Video support can be introduced after image behavior is stable.

## Engineering outcome

Media ingestion uses staging, type validation, size validation, hashing, metadata extraction, repository registration, promotion, and recovery-aware audit metadata.

## Required invariants

* Zuki supports text, images, and video as product scope.
* Large media uses streaming or bounded reads.
* Cancelled or failed media operations do not leave trusted partial output.
* Video support does not block the first MVP.

## Validation gates

* Image capture uses size limits.
* Media hash calculation occurs during bounded processing.
* Staging cleanup handles cancellation and failure.
* Startup reconciliation can identify incomplete media promotion.

## Non-goals

* Advanced video analysis.
* External media extraction.
* AI media processing without approval.
* Sync.

## Exit criteria

Image clipboard items follow the same trusted path as text, and the architecture has a clear path for later video support.

---

# Phase 8: Privacy, Security, and Recovery Hardening

## Purpose

Strengthen behavior that protects sensitive clipboard contents during normal use, failure, and interruption.

## User-visible outcome

Users can trust that clipboard content remains local by default and that interrupted operations recover predictably.

## Engineering outcome

The product has privacy tests, startup reconciliation, failure cleanup, security review coverage, and clear audit separation.

## Required invariants

* Clipboard contents do not appear in logs, traces, audit records, telemetry, crash reports, panic output, or debug dumps.
* External transfers require explicit user action.
* Recovery handles interrupted captures, indexing, AI processing records, and media promotion.
* Audit logs store operational facts only.

## Validation gates

* Tests scan logs and error paths for content leakage.
* Startup reconciliation handles orphaned staging files and pending records.
* Security review covers IPC, storage, logging, AI boundaries, and media paths.
* Failure cases leave no partial trusted content.

## Non-goals

* New product workflows.
* Sync.
* Plugin architecture.
* New AI provider behavior.

## Exit criteria

The application can tolerate expected interruption and failure modes without exposing clipboard contents or corrupting trusted state.

---

# Phase 9: Packaging and Cross-Platform Release

## Purpose

Prepare Zuki for installation and use on supported desktop platforms.

## User-visible outcome

Users can install, launch, update, and remove Zuki using platform-appropriate packages.

## Engineering outcome

Build, signing, packaging, update, and release documentation paths are defined and validated for supported platforms.

## Required invariants

* Packaging does not weaken local capture defaults.
* Platform integrations do not bypass Rust authority.
* Crash reports and diagnostics do not include clipboard contents.
* User documentation explains privacy and AI behavior plainly.

## Validation gates

* Platform packages install and launch.
* Clipboard permissions and platform prompts are documented.
* Release notes state known limitations.
* Operator and user docs cover settings, recovery, and AI controls.

## Non-goals

* Changing core architecture for a platform shortcut.
* Sync.
* Plugin architecture.
* AI actions without explicit user approval.

## Exit criteria

Zuki can be packaged and evaluated on supported platforms without changing the approved trust model.

---

# Phase 10: Production Readiness

## Purpose

Decide whether Zuki is ready for production use.

## User-visible outcome

Users receive a predictable clipboard manager with local capture, search, preview, paste, reuse, AI provenance, privacy controls, and documented limits.

## Engineering outcome

The release has validated workflows, security coverage, recovery behavior, documentation, packaging evidence, and human architectural review.

## Required invariants

* Production readiness requires more than passing tests.
* Clipboard privacy rules remain enforced.
* AI approval and provenance remain visible.
* Original and derived content remain separate.
* Search remains a primary workflow.

## Validation gates

* MVP loop works end to end.
* Beta workflow coverage is validated.
* Security tests cover privacy, IPC, storage, logging, recovery, media, and AI boundaries.
* Documentation explains what Zuki does, what stays local, and when AI is used.
* Human review confirms no authority bypasses were introduced.

## Non-goals

* Declaring unsupported features available.
* Making sync a release blocker.
* Making plugin architecture a release blocker.
* Requiring local model support before release.

## Exit criteria

The product is ready for production release when the supported workflows, privacy guarantees, packaging, recovery behavior, and documentation are validated against repository governance.
