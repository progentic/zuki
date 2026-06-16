# Zuki Documentation Clarity and Structure Standard

## Purpose

Documentation is a product feature.

Zuki is an AI-powered, cross-platform Clipboard Manager for text, images, and video.

Zuki helps users capture, search, filter, inspect, transform, paste, and reuse clipboard history.

The purpose of documentation is to help people successfully use, operate, maintain, and contribute to Zuki.

Documentation should reduce effort.

Documentation should not demonstrate expertise.

Readers should spend their mental energy understanding the product, not decoding the language used to describe it.

---

# 1. Documentation Principles

**Classification: INVARIANT**

These principles apply to all documentation.

---

## Product Identity First

Documentation must describe Zuki as a Clipboard Manager before describing implementation details.

Good:

```text
Zuki helps you find and reuse text, images, and video you copied earlier.
```

Bad:

```text
The application uses Rust, SQLite, and Tauri.
```

Technology choices belong later.

---

## Problem Before Implementation

Documentation should explain:

```text
What problem exists?
Why does it matter?
How does this help?
```

before discussing implementation details.

Good:

```text
Clipboard history often contains useful work that is hard to find later. Zuki keeps that history searchable on your device.
```

Bad:

```text
The application stores clipboard records in SQLite.
```

---

## Outcome Before Features

Users care about outcomes.

Features are implementation details.

Bad:

```text
Provides AI tagging and typed validation.
```

Good:

```text
Helps you find copied items faster and understand whether an item was changed by AI.
```

Every feature description should explain user value.

---

## Clipboard Privacy Must Be Plain

Documentation must explain how Zuki protects clipboard contents.

User-facing documentation must clearly state:

```text
Clipboard capture is local by default.
AI features are opt-in.
Users choose what content is sent to an AI model.
Clipboard contents are not used in logs, telemetry, crash reports, or audit records.
```

Do not bury privacy behavior in technical sections.

---

## Plain Language

Prefer the simplest accurate word.

Examples:

| Avoid         | Prefer     |
| ------------- | ---------- |
| Utilize       | Use        |
| Leverage      | Use        |
| Execute       | Run        |
| Instantiate   | Create     |
| Facilitate    | Help       |
| Configuration | Settings   |
| Artifact      | File       |
| Orchestrate   | Coordinate |
| Provision     | Set Up     |


Technical terminology should only be used when necessary.

---

## One Idea At A Time

Documentation should be easy to scan.

Prefer:

```text
Short sentences.

Short paragraphs.

One idea per section.
```

Avoid large blocks of dense text.

---

## Explain Acronyms

Do not assume readers know abbreviations.

Good:

```text
Application Programming Interface (API)
```

Bad:

```text
API
```

on first use.

---

# 2. Audience Contracts

**Classification: INVARIANT**

Every document must have a clearly defined audience.

Do not mix audiences.

---

## User Documentation

Location:

```text
docs/user/
```

Audience:

```text
End users
```

Focus:

```text
Capture
Search
Filter
Inspect
Transform
Paste
Reuse
Privacy
AI visibility
```

Technical implementation details should be minimized.

Every user-facing document must answer:

```text
What is Zuki?
Why does clipboard history matter?
How do I start?
What success looks like
What happens next?
What stays local?
When is AI used?
```

---

## Operator Documentation

Location:

```text
docs/operator/
```

Audience:

```text
Administrators
Operators
Support Personnel
```

Focus:

```text
Deployment
Settings
Monitoring
Backup
Recovery
Troubleshooting
Privacy controls
AI provider controls
```

Every operator document should contain:

```text
Purpose
Requirements
Monitoring
Failure Modes
Recovery
Privacy Notes
AI Boundary Notes
```

---

## Developer Documentation

Location:

```text
docs/developer/
```

Audience:

```text
Engineers
Maintainers
Contributors
```

Focus:

```text
Architecture
Data Flow
Trust Boundaries
Clipboard Capture
Search
AI Processing
Media Processing
Implementation
```

Developer documentation is intentionally flexible.

It should contain the structure necessary to explain the topic completely.

---

# 3. Context-First Rule

**Classification: INVARIANT**

Technical terminology may only appear after explaining why it matters.

Bad:

```text
Zuki uses SQLite.
```

Good:

```text
Your clipboard history is stored locally on your device.

Zuki uses SQLite to provide this local storage.
```

Readers should understand the benefit before the implementation.

---

# 4. Documentation Structure Rules

**Classification: GUIDELINE**

Documentation should be organized from simple to detailed.

Preferred order:

```text
Purpose
Outcome
Quick Start
Examples
Details
Reference
```

A reader should be able to stop early and still succeed.

---

# 5. Quick Start Requirement

**Classification: INVARIANT**

User documentation should provide a fast path to success.

The goal is to help a new user achieve a successful outcome as quickly as possible.

For Zuki, the first successful outcome should usually be:

```text
Install
Run
Copy something
Find it in history
Preview it
Paste or reuse it
```

Avoid:

```text
Ten pages of concepts before first use.
```

Prefer:

```text
Install
Run
Verify capture
Search
Reuse
Learn more
```

---

# 6. AI Documentation Requirement

**Classification: INVARIANT**

AI documentation must be explicit.

Any AI feature must explain:

```text
What content is used
Whether the content stays local
Whether the content is sent externally
What the AI produces
How the result is labeled
How the user accepts, edits, or discards the result
```

Documentation must not imply that AI output is original clipboard content.

---

# 7. Documentation Clarity Audit

**Classification: GUIDELINE**

Before release branches are finalized, user-facing materials should undergo a Documentation Clarity Audit.

---

## The 15-Second Test

A reader should be able to scan the top portion of a document and answer:

```text
What does Zuki do?
Why should I care?
What stays private?
```

within fifteen seconds.

---

## Cognitive Load Review

Ask:

```text
Are sentences too long?
Are multiple concepts introduced together?
Does the reader need prior knowledge?
Does the document explain clipboard privacy clearly?
Does the document explain AI behavior clearly?
```

Reduce complexity whenever possible.

---

## Success Visibility

Instructions should explain:

```text
What to do
What success looks like
What to do if it fails
```

---

# 8. Documentation Trustworthiness

**Classification: INVARIANT**

Documentation must accurately describe reality.

Required:

```text
Capabilities
Limitations
Known Constraints
Risks
Non-Goals
Local behavior
External behavior
AI behavior
```

Avoid marketing language.

Avoid overstating functionality.

Trust is earned through accuracy.

---

# 9. Documentation Review Checklist

**Classification: GUIDELINE**

Before publishing documentation verify:

```text
Zuki is described as a Clipboard Manager
Problem explained before implementation
Benefits explained before features
Clipboard privacy explained clearly
AI behavior explained clearly
Audience clearly identified
Acronyms explained
Terminology consistent
Instructions actionable
Success conditions visible
Limitations documented
Examples included
```

---

# 10. Documentation Success Criteria

**Classification: INVARIANT**

Repository documentation is successful when a first-time visitor can answer:

```text
What is Zuki?
What problem does it solve?
Why should I use it?
How do I start?
What happens next?
What stays local?
When is AI used?
```

If those questions cannot be answered quickly, the documentation should be simplified.

---

# Final Principle

Documentation should reduce effort.

The reader should never need to decode the language before understanding the product.

For Zuki, documentation should make one fact clear immediately:

```text
Zuki helps users reuse clipboard history while keeping control over sensitive clipboard contents.
```
