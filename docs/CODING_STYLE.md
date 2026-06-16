# Zuki Coding Style and Implementation Standard

## Purpose

This document defines how source code is written in this repository.

Zuki is an AI-powered, cross-platform Clipboard Manager for text, images, and video.

The goals are:

1. Security
2. Maintainability
3. Readability
4. Predictability
5. Testability

Zuki handles sensitive clipboard data.

Clipboard data may include passwords, API keys, source code, personal information, financial data, internal documents, images, screenshots, and video.

Code must make safe behavior obvious and unsafe behavior difficult.

---

# Governance Relationship

This document governs implementation standards.

When standards conflict:

1. `docs/GOVERNANCE.md` takes precedence.
2. `docs/ARCHITECTURE.md` takes precedence over implementation choices.
3. `docs/UI-DESIGN.md` takes precedence over implementation choices affecting user experience.
4. `docs/DOCUMENTATION.md` governs communication standards.

This document defines how code is written within those constraints.

---

# Core Principles

## Prefer Simple Over Clever

Write code that a future maintainer can understand quickly.

Good:

```rust
if user.is_admin() {
    return Ok(());
}
```

Bad:

```rust
(user.role == Role::Admin)
    .then_some(())
    .ok_or(AppError::Unauthorized)?;
```

Simple code is easier to audit, test, and repair.

---

## Make Illegal States Impossible

Use types to prevent invalid combinations.

Good:

```rust
enum ClipboardItemState {
    Captured,
    Indexed,
    Archived,
    Deleted,
}
```

Bad:

```rust
struct ClipboardItemState {
    captured: bool,
    indexed: bool,
    archived: bool,
    deleted: bool,
}
```

Types should carry policy.

---

## Explicit Over Implicit

Do not hide important behavior inside unrelated functions.

Good:

```rust
save_settings(settings)?;
reload_configuration()?;
```

Bad:

```rust
save_settings(settings)?;
```

when `save_settings()` secretly reloads configuration.

A function name should accurately describe its behavior.

---

## Human-Readable Names

Use complete names.

Good:

```rust
let clipboard_item_limit_bytes = config.clipboard_item_limit_bytes;
```

Bad:

```rust
let cilb = config.clipboard_item_limit_bytes;
```

Avoid abbreviations unless universally understood.

---

# Clipboard Data Standards

## Sensitive Clipboard Data

**Classification: INVARIANT**

Clipboard contents must not be logged.

Clipboard contents must not appear in:

```text
Logs
Traces
Audit records
Panic output
Error strings
Telemetry
Crash reports
Debug dumps
```

This applies to:

```text
Plain text
Rich text
HTML fragments
Source code
Images
Video
Screenshots
Files
AI prompt payloads
AI model responses that contain clipboard content
Extracted secrets
```

Audit records must store operational facts only:

```text
Operation
Timestamp
Actor
Target identifier
Result
Request ID
```

Audit records must not store clipboard content, clipboard previews, raw transformed text, extracted secrets, or AI prompt payloads.

---

## Clipboard Contents Are Untrusted Input

**Classification: INVARIANT**

All clipboard content must be treated as untrusted input.

Clipboard items must be validated for supported type, size, structure, and storage safety before they are:

```text
Stored
Indexed
Rendered
Transformed
Sent to AI
Exported
Pasted by Zuki
```

HTML and rich text must be sanitized before display.

File paths copied from the clipboard must not be trusted as safe filesystem paths.

Source code copied from the clipboard must never be executed automatically.

---

## Original and Derived Content Must Be Separate

**Classification: INVARIANT**

Original clipboard content must be distinguishable from derived content.

Derived content includes:

```text
AI summaries
AI tags
AI classifications
AI rewrites
Extracted fields
Generated snippets
User-edited variants
```

A transformation must not overwrite the original clipboard item unless the user explicitly chooses that action.

---

# Rust Ownership Rules

**Classification: INVARIANT**

Services own business logic.

Repositories own persistence.

Commands own translation between IPC and services.

Models own domain structures.

No layer may assume the responsibility of another layer.

Clipboard capture, AI policy checks, and external-transfer decisions belong in Rust service logic, not the frontend.

---

# Function Design

## One Function, One Responsibility

Good:

```rust
fn calculate_clipboard_item_hash(path: &Path) -> Result<ContentHash, AppError>
```

Bad:

```rust
fn capture_and_index_and_summarize_and_store(...)
```

Split work into clear steps.

---

## Keep Functions Small

**Classification: GUIDELINE**

Target:

```text
10–30 lines: preferred
50 lines: review carefully
100+ lines: usually requires decomposition
```

Long functions are harder to audit and test.

---

## Limit Nesting

**Classification: GUIDELINE**

Prefer guard clauses and early returns.

Good:

```rust
if !user.can_process_clipboard_item() {
    return Err(AppError::Unauthorized);
}

process_clipboard_item().await?;
```

Bad:

```rust
if user.can_process_clipboard_item() {
    if item_exists {
        if storage_ready {
            process_clipboard_item().await?;
        }
    }
}
```

Deep nesting hides the primary execution path.

---

# Error Handling

## Use Typed Errors

**Classification: INVARIANT**

Do not use:

```rust
Result<T, String>
```

Use structured errors:

```rust
pub enum AppError {
    Unauthorized,
    Validation {
        field: String,
        reason: String,
    },
    Io {
        source: std::io::Error,
        path: std::path::PathBuf,
    },
    LimitExceeded {
        limit_bytes: u64,
        actual_bytes: u64,
    },
    ExternalAiApprovalRequired,
}
```

Errors are structured data.

The frontend must never parse error strings.

Error messages must not contain clipboard content.

---

## No Silent Failures

Bad:

```rust
let _ = save_clipboard_item();
```

Good:

```rust
save_clipboard_item()?;
```

If an error is intentionally ignored, document why.

---

# Media and Large Content Standards

## Always Stream Large Content

**Classification: INVARIANT**

Never read large images, video, files, or rich clipboard payloads entirely into memory without a defined size bound.

Good:

```rust
let file = tokio::fs::File::open(path).await?;
let reader = tokio::io::BufReader::new(file);
```

Bad:

```rust
let contents = tokio::fs::read(path).await?;
```

---

## Hash While Reading

**Classification: GUIDELINE**

Hash during the streaming pass.

Avoid redundant full-content reads.

---

## Support Cancellation

**Classification: INVARIANT**

Long-running operations must accept a cancellation mechanism.

Use:

```rust
tokio_util::sync::CancellationToken
```

Example:

```rust
pub async fn process_clipboard_media(
    request: ClipboardMediaRequest,
    cancel: CancellationToken,
) -> Result<ClipboardMediaResult, AppError>
```

Streaming loops must check cancellation.

---

## Leave No Partial Trusted Content

**Classification: INVARIANT**

Cancelled or failed media operations must not leave trusted partial output.

Required behavior:

```text
Write to staging
Validate
Hash
Commit by rename
Clean up staging on failure
```

---

# SQLite Standards

## Repository Pattern

**Classification: INVARIANT**

Raw SQL belongs only in repositories.

Database logic must not appear in:

```text
Frontend
Tauri Commands
Services
```

---

## Required Pragmas

**Classification: INVARIANT**

Every SQLite connection must enable:

```sql
PRAGMA foreign_keys = ON;
PRAGMA journal_mode = WAL;
```

---

## Transactional Writes

**Classification: INVARIANT**

All multi-step writes must use transactions.

Good:

```rust
let mut transaction = pool.begin().await?;

repository.write_item(&mut transaction).await?;
repository.write_metadata(&mut transaction).await?;

transaction.commit().await?;
```

---

## Migrations Are Required

Use:

```text
sqlx::migrate!
refinery
```

Never alter production schema manually.

---

# Logging Standards

## Use Structured Logging

**Classification: INVARIANT**

Use `tracing`.

Good:

```rust
info!(clipboard_item_id = %clipboard_item_id, "clipboard item indexed");
```

Bad:

```rust
info!("clipboard item indexed: {}", clipboard_contents);
```

---

## Never Log Sensitive Data

Never log:

```text
Passwords
Tokens
API Keys
Private Keys
Clipboard Contents
File Contents
Sensitive Documents
Personal Data
AI Prompt Payloads
AI Responses Containing Clipboard Content
```

Log metadata only.

---

## Audit Logs Are Separate

Audit logs must record:

```text
Actor
Action
Target identifier
Timestamp
Result
Request ID
```

Audit records should be isolated from normal application logs.

Audit records must not store clipboard content.

---

# AI Implementation Standards

## Explicit User Approval Required

**Classification: INVARIANT**

External AI processing requires explicit user approval.

Code must not infer approval from:

```text
Item selection
Preview display
Search input
Hover state
Automatic tagging settings
Application startup
```

Approval must be tied to a specific operation and a specific clipboard item or item set.

---

## Prompt Construction Is a Boundary

**Classification: INVARIANT**

Prompt construction must happen inside an approved service path.

The frontend must not build final prompts containing clipboard contents for external model calls.

Prompt payloads must not be logged.

---

# TypeScript Standards

## Strict TypeScript Required

**Classification: INVARIANT**

`tsconfig.json` must include:

```json
{
  "compilerOptions": {
    "strict": true,
    "noImplicitAny": true,
    "exactOptionalPropertyTypes": true
  }
}
```

---

## Ban `any`

ESLint must enforce:

```json
{
  "@typescript-eslint/no-explicit-any": "error"
}
```

Use `unknown` and narrow appropriately.

---

## UI State Must Be Explicit

Use discriminated unions.

Good:

```typescript
type ClipboardItemState =
  | { kind: "captured" }
  | { kind: "indexed"; searchable: true }
  | { kind: "aiProcessed"; externallySent: boolean }
  | { kind: "failed"; message: string }
  | { kind: "deleted" };
```

Bad:

```typescript
type ClipboardItemState = {
  indexed?: boolean;
  aiProcessed?: boolean;
  deleted?: boolean;
};
```

Invalid UI states should be impossible to represent.

---

# React Standards

## Components Should Be Focused

Good:

```text
ClipboardHistoryList
ClipboardPreview
AiActionPanel
MetadataPanel
SearchBar
FilterChips
```

Bad:

```text
MegaDashboardComponent
```

Large components hide behavior.

---

## Prefer Composition

Build small components and compose them.

Avoid inheritance-style patterns.

---

# Testing Standards

## Test Behavior

Test outcomes, not implementation details.

Good:

```rust
assert_eq!(result.status, ClipboardItemStatus::Indexed);
```

---

## Required Security Tests

**Classification: INVARIANT**

```text
test_clipboard_text_not_logged
test_clipboard_image_not_logged
test_clipboard_video_not_logged
test_ai_prompt_payload_not_logged
test_external_ai_requires_user_approval
test_clipboard_content_rejected_when_limit_exceeded
test_invalid_command_input_rejected
test_html_clipboard_content_sanitized_before_display
test_path_traversal_blocked_for_clipboard_file_references
test_panic_output_excludes_clipboard_content
```

---

## Required Media Tests

**Classification: INVARIANT**

```text
Streaming behavior
Cancellation
Hash consistency
Item size enforcement
Partial content cleanup
Staging-to-final commit behavior
Image metadata extraction without raw content leakage
Video metadata extraction without raw content leakage
```

---

# Tooling Enforcement

## Rust

Required:

```text
rustfmt
clippy
cargo test
```

CI must run:

```bash
cargo fmt --check
cargo clippy -- -D warnings
cargo test
```

Use `clippy::pedantic` where practical.

If a lint is intentionally disabled, explain why at the narrowest scope.

---

## Dependency Review

Recommended:

```text
cargo-deny
cargo-audit
```

Review:

```text
Licenses
Known vulnerabilities
Unmaintained crates
Duplicate versions
Native build risk
Clipboard access risk
AI provider SDK risk
Media processing risk
```

---

## TypeScript

CI must run:

```bash
npm run lint
npm run typecheck
npm test
```

Required checks:

```text
No explicit any
Strict TypeScript
No unused variables
No unreachable code
No clipboard content in test snapshots
```

---

# Final Rule

Write code for the next engineer.

Assume they are intelligent.

Assume they are unfamiliar with the code.

Make intent visible.

Make the safe path obvious.

Make the dangerous path difficult.

For Zuki, dangerous means any path that can silently expose, transform, transmit, execute, or lose clipboard contents.
