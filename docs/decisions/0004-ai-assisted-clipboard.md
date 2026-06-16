# ADR 0004: AI-Assisted Clipboard Processing

## Status

Accepted

## Context

Zuki is an AI-powered, cross-platform Clipboard Manager for text, images, and video.

Clipboard contents commonly include sensitive information such as passwords, API keys, source code, personal information, financial data, internal documents, screenshots, images, and video.

AI features can improve search, classification, rewriting, summarization, tagging, and reuse.

These features also introduce risk because clipboard data may leave the local device if sent to an external model.

The system must protect user control, prevent silent disclosure, and make AI processing visible.

## Decision

Clipboard capture remains local by default.

AI features are opt-in.

Users explicitly choose which clipboard items are sent to an AI model.

The application must clearly identify when clipboard content has been processed by AI and whether any content was sent externally.

AI systems may summarize, classify, rewrite, tag, search, and extract structured information from clipboard contents.

AI systems must not automatically export, share, execute, paste, or externally transmit clipboard contents without explicit user approval.

Original clipboard content must remain distinguishable from AI-generated or AI-assisted content.

## Consequences

The product must maintain clear boundaries between original clipboard content and AI-generated content.

The UI must show AI provenance.

The audit system must record operations without storing clipboard contents.

The storage model must distinguish captured content, metadata, tags, AI-derived metadata, and external-processing state.

The implementation must prevent clipboard contents from entering logs, traces, panic output, telemetry, crash reports, and audit records.

External AI processing requires explicit user approval tied to a specific operation and clipboard item or item set.

## Non-Goals

This decision does not require all AI processing to be remote.

This decision does not prevent future local model support.

This decision does not allow automatic execution of clipboard contents.

This decision does not permit silent external synchronization of clipboard contents.
