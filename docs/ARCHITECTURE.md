# Zuki Architecture Governance Standard

## Purpose

This document defines the structural boundaries, trust model, authority model, and data flow rules for Zuki.

Zuki is an AI-powered, cross-platform Clipboard Manager for text, images, and video.

Zuki captures clipboard history, helps users find prior items, supports inspection and reuse, and provides opt-in AI assistance for summarization, classification, tagging, rewriting, and extraction.

Architecture exists to make secure behavior the default path and unsafe behavior difficult to implement.

This document governs system structure.

It does not govern implementation style, documentation style, or visual design.

---

# 1. Architectural Invariants

**Classification: INVARIANT**

The following rules are repository law.

They cannot be bypassed for convenience, speed, simplicity, or performance optimization.

---

## Product Identity

Zuki is not a general-purpose productivity application.

Zuki is a local-first Clipboard Manager with AI-assisted workflows.

Zuki handles clipboard items that may contain:

```text
Passwords
API keys
Source code
Personal information
Financial data
Internal documents
Images
Video
Screenshots
Rich text
Plain text
```

The core workflow is:

```text
Capture
Find
Inspect
Transform
Paste
Reuse
```

Every architectural decision must protect this workflow without weakening privacy, user control, or trust boundaries.

---

## The Inward Authority Law

Trust decreases as code moves outward.

All operations must follow this flow:

```text
UI
  ↓
Tauri Commands
  ↓
Services
  ↓
Repositories
  ↓
Storage
```

Every layer has a single responsibility.

No layer may bypass another layer.

---

## Zero Direct Bypass

The following are prohibited:

```text
UI → SQLite

UI → Filesystem

UI → Services

Tauri Command → SQLite

Tauri Command → Filesystem
```

Every operation must follow the approved authority path.

---

## Unidirectional Dependencies

Dependencies flow inward only.

Allowed:

```text
Service → Repository
Repository → Storage
```

Prohibited:

```text
Repository → Service
Repository → Command
Storage → Repository
```

Lower-level systems must never depend on higher-level systems.

---

## Rust Authority Isolation

Rust owns:

```text
Validation
Authorization
Business Rules
Clipboard Capture
Clipboard Classification
File Access
Database Access
Security Controls
Audit Logging
System Integration
AI Boundary Enforcement
```

The frontend owns:

```text
Rendering
Navigation
Layout
Interaction
Presentation
```

The frontend is not an authority boundary.

The frontend must not decide whether sensitive clipboard content may be stored, exported, pasted, transformed, or sent to an AI service.

---

## No Raw SQL Leakage

Raw SQL statements belong only inside repository structures.

The following locations may not contain SQL:

```text
Frontend
Commands
Services
```

---

## Clipboard Authority Boundary

Clipboard contents are sensitive.

The system must treat clipboard contents as untrusted input.

Clipboard items are validated for supported type, size, structure, and storage safety before persistence.

Validation does not semantically approve arbitrary clipboard content.

Clipboard contents must never be:

```text
Logged
Included in telemetry
Included in traces
Included in crash reports
Included in audit records
Sent to external services without explicit user action
```

Clipboard contents may only cross process, storage, or network boundaries through an explicitly defined application path.

This applies to all supported clipboard media:

```text
Text
Images
Video
Files
Rich text
HTML fragments
Code snippets
```

---

## AI Boundary

AI features must be opt-in and user-directed.

AI systems may help users:

```text
Summarize clipboard contents
Classify clipboard contents
Rewrite clipboard contents
Tag clipboard items
Search clipboard history
Extract structured data
```

AI systems must not automatically:

```text
Export clipboard contents
Share clipboard contents
Execute clipboard contents
Paste clipboard contents
Send clipboard contents to external services
```

without explicit user approval.

The user must always be able to distinguish local clipboard capture from AI-assisted processing.

---

## Local Capture Boundary

Clipboard capture remains local by default.

Captured clipboard content must be stored, indexed, searched, and previewed locally unless the user explicitly chooses an operation that requires external processing.

External AI processing must be visible, intentional, and attributable.

---

# 2. Trust Boundaries

**Classification: INVARIANT**

The system contains explicit trust boundaries.

---

## UI Boundary

The frontend is untrusted.

The frontend may:

```text
Display information
Collect user input
Request actions
Render results
```

The frontend may not:

```text
Authorize actions
Evaluate permissions
Modify protected resources
Access databases directly
Access files directly
Send clipboard contents externally by itself
Decide whether AI processing is allowed
```

---

## IPC Boundary

All communication across the Tauri boundary must use explicit types.

Allowed:

```text
Request DTOs
Response DTOs
Typed Errors
Opaque Identifiers
```

Prohibited:

```text
Raw JSON blobs
Dynamic maps
Filesystem paths
Security tokens
Raw clipboard payloads where an opaque item identifier is sufficient
```

Clipboard content should cross the IPC boundary only when required for display, preview, paste, or a user-approved transformation.

---

## Storage Boundary

Storage engines are implementation details.

Services must never depend on:

```text
SQLite-specific logic
Filesystem layout details
Table structure assumptions
```

Repositories isolate storage concerns.

---

## External Service Boundary

External services are outside the local trust boundary.

External services include:

```text
Cloud AI models
Remote search services
Telemetry systems
Crash reporting systems
Synchronization services
```

Clipboard contents may not be sent to these services unless the user performs an explicit action that requires that transfer.

Any external transfer must record metadata about the operation without recording the clipboard content itself.

---

# 3. Data Flow Model

**Classification: INVARIANT**

The system must have one obvious path for every operation.

---

## Read Flow

```text
UI
  ↓
Command
  ↓
Service
  ↓
Repository
  ↓
Storage

Storage
  ↓
Repository
  ↓
Service
  ↓
Command
  ↓
UI
```

---

## Write Flow

```text
UI
  ↓
Command
  ↓
Service
  ↓
Repository
  ↓
Storage
```

Validation occurs before persistence, but it is not a standalone architectural layer.

Commands validate typed request and response shapes at the IPC boundary.

Services own business validation, policy checks, and authorization before calling repositories.

---

## Clipboard Capture Flow

```text
Operating System Clipboard
  ↓
Capture Adapter
  ↓
Type Detection
  ↓
Size and Policy Validation
  ↓
Sensitive Data Guard
  ↓
Hash
  ↓
Repository Registration
  ↓
Encrypted Content Storage
  ↓
Metadata Index
```

Clipboard items are not trusted until validation completes.

Clipboard capture must preserve enough metadata for the user to understand what was captured and when it was captured.

---

## Clipboard Reuse Flow

```text
UI Selection
  ↓
Command
  ↓
Service Authorization
  ↓
Repository Read
  ↓
Content Decode
  ↓
Paste Preparation
  ↓
Operating System Clipboard
```

Pasting is a user-directed action.

Zuki must not automatically paste or execute clipboard contents without explicit user action.

---

## AI Processing Flow

```text
UI Selection
  ↓
User Approval
  ↓
Command
  ↓
Service Policy Check
  ↓
Content Read
  ↓
Prompt Construction
  ↓
AI Provider Boundary
  ↓
Result Validation
  ↓
AI-Derived Metadata Storage
  ↓
User Review
```

AI results are derived content.

AI results must not overwrite original clipboard content unless the user explicitly chooses to save or replace content.

---

## Media Ingestion Flow

```text
Clipboard Media Item
  ↓
Staging
  ↓
Type Validation
  ↓
Size Validation
  ↓
Hash
  ↓
Metadata Extraction
  ↓
Repository Registration
  ↓
Promotion
  ↓
Audit Record
```

Images and video must use streaming or bounded reads.

Large media items must not be loaded into memory without a clear size limit.

---

# 4. Failure Recovery Model

**Classification: INVARIANT**

The system must remain recoverable after interruption.

---

## Startup Reconciliation

The application must reconcile:

```text
Orphaned staging files
Pending clipboard captures
Interrupted imports
Incomplete exports
Incomplete AI processing records
Incomplete media promotions
```

when Zuki starts.

---

## Multi-Medium Writes

Database writes and filesystem writes cannot be made truly atomic together.

The approved pattern is:

```text
Write to staging
Validate
Hash
Begin transaction
Register pending state
Promote file
Commit transaction
Reconcile on startup
```

The system must tolerate crashes between any two steps.

---

# 5. Clipboard Item Model

**Classification: GUIDELINE**

A clipboard item should separate sensitive content from operational metadata.

Recommended conceptual fields:

```text
Item ID
Content type
Capture timestamp
Source application, when available
Favorite state
Archive state
Tags
AI processing state
External transmission state
Content hash
Encrypted content reference
Preview availability flag
Media dimensions, when applicable
Media duration, when applicable
```

The system should avoid spreading raw clipboard content across unrelated tables, logs, queues, or UI state.

Original clipboard content, AI-generated content, and user-edited content must be distinguishable.

---

# 6. Architectural Guidance

**Classification: GUIDELINE**

These patterns are strongly preferred.

---

## Workload Isolation

Long-running tasks should execute outside the primary UI execution path.

Examples:

```text
Image processing
Video processing
Indexing
Search indexing
AI processing
Imports
Exports
Scanning
Hashing
Synchronization
```

---

## Explicit Types

Prefer explicit structures over generic containers.

Good:

```rust
struct ClipboardCaptureRequest
struct ClipboardItemSummary
struct AiProcessingRequest
struct AiProcessingResult
```

Bad:

```rust
HashMap<String, Value>
serde_json::Value
```

for internal application contracts.

---

## Single Path Principle

Every operation should have one obvious implementation path.

Avoid:

```text
Primary capture path
Secondary capture path
Legacy capture path
```

Multiple paths increase maintenance cost and create hidden security gaps.

---

# 7. Human Architectural Integrity Review

**Classification: INVARIANT**

Passing CI does not imply architectural approval.

Every structural pull request must be reviewed using the following questions.

---

## Trust Direction

Does this change move authority outward?

---

## Boundary Integrity

Does this expose protected system details across a trust boundary?

---

## Clipboard Safety

Could clipboard contents appear in logs, traces, audit records, telemetry, crash reports, or panic output?

---

## AI Control

Could AI processing happen without clear user approval?

---

## Coupling

Does this introduce circular dependencies?

---

## Redundancy

Does this create a second pathway for an existing operation?

---

## Recoverability

Can the system recover safely from interruption?

---

## Traceability

Can an unfamiliar engineer trace the data flow without stepping through the entire codebase?

If the answer is no, the architecture should be simplified.

---

# Final Principle

Architecture exists to make the correct implementation the easiest implementation.

For Zuki, the correct implementation protects clipboard contents first.

When implementation convenience conflicts with clipboard safety, user control, or architectural integrity, architectural integrity wins.
