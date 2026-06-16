# Zuki Repository Governance & Amendment Standard

## Mission

Build Zuki, an AI-powered, cross-platform Clipboard Manager for text, images, and video.

Zuki helps users capture, search, filter, inspect, transform, paste, and reuse clipboard history.

Zuki must do this without turning the clipboard into a leakage surface.

The repository exists to produce software that is:

* Secure
* Understandable
* Maintainable
* Predictable
* Auditable
* Local-first by default
* Explicit about AI processing

Governance exists to preserve those properties over time.

---

# 1. Constitutional Precedence Hierarchy

When repository standards conflict, resolution must follow this order:

1. `docs/GOVERNANCE.md`
2. `docs/ARCHITECTURE.md`
3. `docs/UI-DESIGN.md`
4. `docs/CODING_STYLE.md`
5. `docs/DOCUMENTATION.md`
6. Local implementation preferences

Higher-precedence documents override lower-precedence documents.

Examples:

* A coding shortcut cannot violate an architectural invariant.
* A UI convenience cannot violate a trust boundary.
* An AI feature cannot bypass explicit user approval.
* Documentation clarity cannot override architectural correctness.

---

# 2. Rule Classification System

Every rule in repository governance must be classified as one of the following.

## Invariant [INVARIANT]

An absolute, non-negotiable rule.

Violations block merge.

Examples:

* Authority flows inward.
* Clipboard contents are not logged.
* Raw SQL remains inside repositories.
* User-facing errors must be structured.
* External AI processing requires explicit user approval.

There is no exception process for invariants.

---

## Guideline [GUIDELINE]

A strongly preferred practice.

Guidelines may be bypassed only when:

* A documented reason exists.
* The deviation is isolated.
* The tradeoff is explicitly recorded in the pull request.

Examples:

* Preferred function length.
* Preferred layout pattern.
* Preferred documentation structure.

---

## Preference [PREFERENCE]

Advisory guidance.

Preferences improve consistency but never block merges.

Examples:

* Naming preferences.
* Formatting preferences.
* Visual styling preferences.

---

# 3. Amendment Process

Governance documents are repository law.

Changes require elevated review.

## Changes to `docs/GOVERNANCE.md`

Classification: Invariant

Requirements:

* Unanimous maintainer approval
* Human architecture review

Purpose:

Prevent accidental weakening of repository governance.

---

## Changes to `docs/ARCHITECTURE.md`

Classification: Invariant

Requirements:

* Minimum two maintainers
* Architectural integrity review

Major changes require an Architectural Decision Record (ADR).

---

## Changes to `docs/UI-DESIGN.md`

Classification: Invariant

Requirements:

* Minimum two maintainers
* User experience review

Major workflow changes require an ADR.

---

## Changes to `docs/CODING_STYLE.md`

Classification: Invariant

Requirements:

* One maintainer
* CI impact review

---

## Changes to `docs/DOCUMENTATION.md`

Classification: Invariant

Requirements:

* One maintainer
* Audience impact review

---

# 4. Architectural Decision Records

Classification: INVARIANT

Significant architectural decisions must be recorded in:

```text
docs/decisions/
```

Every ADR must contain:

* Title
* Context
* Decision
* Consequences

---

## ADR Triggers

An ADR is required when introducing:

* New trust boundaries
* New persistence mechanisms
* New storage engines
* New IPC patterns
* New security models
* New authentication models
* New workflow models
* New deployment models
* New architectural layers
* New clipboard capture modes
* New media processing paths
* New AI processing paths
* New external data transfer paths
* New synchronization behavior

Minor implementation details do not require ADRs.

---

## ADR Purpose

Architecture documents describe:

```text
What the system is.
```

ADRs describe:

```text
Why the system became that way.
```

Future maintainers should be able to understand historical tradeoffs without relying on tribal knowledge.

---

# 5. Human Review Responsibilities

Classification: INVARIANT

Some repository properties cannot be evaluated automatically.

Human review is required to evaluate:

* Trust boundaries
* Clipboard safety
* AI processing control
* Security assumptions
* Architectural integrity
* User experience impact
* Documentation clarity
* Long-term maintainability

Passing CI does not imply architectural approval.

---

# 6. Guideline Exception Process

Classification: INVARIANT

Guidelines may be bypassed only when:

1. The benefit is documented.
2. The tradeoff is documented.
3. The deviation is isolated.
4. The reviewer agrees the exception is justified.

Example:

```text
Function exceeds preferred length due to a state machine implementation.
```

The reason must be documented in code comments or pull request notes.

---

# 7. Repository Ownership

Classification: GUIDELINE

Every significant subsystem should have a clear owner.

Examples:

```text
UI
Clipboard Capture
Storage
Search
AI Processing
Media Processing
Database
Configuration
Audit
```

Ownership improves review quality and accountability.

---

# 8. Release Governance

Classification: INVARIANT

A release is considered ready only when:

* CI passes
* Required reviews pass
* Documentation is current
* ADRs are merged
* Known security risks are documented
* Clipboard safety risks are reviewed
* AI processing behavior is documented
* External-transfer behavior is documented

Passing tests alone is not sufficient.

---

# 9. Governance Review

Classification: GUIDELINE

Governance should be reviewed periodically.

The purpose of review is:

* Remove obsolete guidance
* Clarify ambiguous language
* Improve maintainability
* Confirm that Zuki still protects clipboard contents by default
* Confirm that AI behavior remains explicit and user-directed

Governance should evolve deliberately, not accidentally.

---

# Final Principle

The repository should optimize for long-term correctness over short-term convenience.

If a change improves speed today but weakens trust boundaries, maintainability, auditability, user understanding, clipboard safety, or AI transparency, the repository should prefer the more durable solution.
