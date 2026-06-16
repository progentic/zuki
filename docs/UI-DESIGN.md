# UI Design & Human Interaction Standard

## Purpose

This document defines how the system is experienced.

The goal is simple:

Build software that feels predictable, understandable, and fast.

Users should never need to guess:

* Where information lives
* What state the application is in
* What action they should take next

The interface exists to support the workflow, not compete with it.

---

# 1. Human Interaction Principles

**Classification: INVARIANT**

These principles apply to every screen, workflow, panel, dialog, wizard, and feature.

---

## Information Before Decoration

The primary purpose of the interface is communication.

Visual styling must never obscure meaning.

The interface should answer:

```text id="7h3p4z"
What am I looking at?
What can I do?
What happened?
What should I do next?
```

before introducing animation, effects, or branding.

---

## Workflow Visibility

Users must always understand:

```text id="4c0iqg"
Current Context
Current State
Available Actions
```

The user should never wonder:

```text id="l71j3t"
Where am I?
Is the application working?
What do I do next?
```

---

## State Preservation

Navigation should preserve user context whenever possible.

Preserve:

```text id="vjlwm4"
Search Terms
Filters
Selected Items
Expanded Panels
Scroll Position
View State
```

Avoid forcing users to repeat work.

---

## Stable Layouts

Users build mental maps.

Controls should remain in predictable locations.

Interface regions should not jump, shift, resize, or reorganize unexpectedly during normal operation.

Consistency reduces cognitive load.

---

## Progressive Disclosure

Show the information required for the current task.

Reveal additional detail when requested.

Do not overwhelm users with every field, option, or metric at once.

---

# 2. Feedback and Visibility

**Classification: INVARIANT**

The system must continuously communicate its state.

---

## Long-Running Operation Visibility

Operations expected to take longer than one second must provide feedback.

Examples:

```text id="owzj9u"
Capturing Clipboard Items
Indexing Clipboard History
Generating Previews
Transforming With AI
Preparing Paste
```

The user must see:

```text id="tz8vs4"
Current Activity
Progress (when available)
Completion State
Failure State
```

The application must never appear frozen.

---

## Loading States

Blank screens are prohibited.

Use:

```text id="q3fuk2"
Skeleton Rows
Loading Indicators
Progress Displays
```

Users should always know the application is working.

---

## Empty States

Empty views must explain:

```text id="yy3h63"
Why nothing is displayed
What the user should do next
```

Example:

```text id="l7c9aa"
No clipboard items found.

Copy text, an image, or a video, or adjust your search filters.
```

---

## Status Visibility

Status should be visible without opening detail views.

Common states:

```text id="c95m2o"
Healthy
Warning
Error
Unknown
```

Terminology must remain consistent throughout the application.

---

# 3. Action Design

**Classification: INVARIANT**

Actions should reduce effort.

---

## Contextual Actions

Actions belong near the object they affect.

Good:

```text id="vfrgqz"
Clipboard Item
Type: Image
Captured: Today

[ Preview ]
[ Paste ]
[ Transform ]
```

Bad:

```text id="l27x8j"
Clipboard Item
Type: Image

...

Toolbar
Actions
Paste
```

Reduce distance between information and action.

---

## Action Hierarchy

Every screen should make the primary action obvious.

Users should not need documentation to determine the next step.

---

## Confirmation Rules

Confirm only:

```text id="1u4tsd"
Deletion
Destructive Changes
Irreversible Operations
```

Do not confirm routine actions.

Excessive confirmations train users to ignore warnings.

---

# 4. Error Design

**Classification: INVARIANT**

Every user-facing error must provide:

```text id="wzrmh5"
What happened
Why it happened
What to do next
```

Bad:

```text id="6lfxsv"
Error 0x8004
```

Good:

```text id="n9vdbm"
Unable to connect to the agent.

The agent service is unavailable.

Verify the service is running and try again.
```

Bare exception messages are prohibited.

---

# 5. Accessibility

**Classification: INVARIANT**

The interface must remain understandable to the widest possible audience.

---

## Color Usage

Color should communicate state.

Not decoration.

Never rely solely on color.

Pair color with:

```text id="jtxx0m"
Text
Icons
Labels
```

---

## Icons

Icons support text.

Icons do not replace text.

Good:

```text id="dx4dmz"
⚙ Settings
```

Bad:

```text id="kq6t0p"
⚙
```

Assume users do not memorize icon meanings.

---

## Typography

Prefer readability over style.

Use:

```text id="jkrxgn"
Clear Hierarchy
Consistent Sizing
Readable Fonts
```

Avoid decorative typography.

---

# 6. Layout Guidance

**Classification: GUIDELINE**

The following patterns are strongly recommended but not required.

---

## Three-Pane Command Center

Preferred for administrative and operational tools.

```text id="8p7gjq"
Navigation
    ↓
Discovery
    ↓
Inspection
```

Example:

```text id="gtjlwm"
Left Rail
Center Workspace
Right Detail Panel
```

---

## Search-First Workflows

Search should be immediately visible.

Do not hide search behind menus.

Search is a primary workflow.

Treat it as a first-class feature.

---

## Meaningful Density

Users scan before they read.

Rows should expose:

```text id="m2aqr3"
Name
Status
Identifier
Important Metadata
```

Avoid unnecessary prose.

---

## Detail Panel Order

Preferred order:

```text id="r7h3ot"
Name
Status
Summary
Metadata
Actions
Documentation
```

---

# 7. Frontend and Backend Responsibilities

**Classification: INVARIANT**

The frontend owns:

```text id="j19yvk"
Rendering
Layout
Navigation
Interaction
Presentation
```

Rust owns:

```text id="v4a8em"
Validation
Authorization
Business Logic
State Management
File Access
Database Access
System Integration
```

The UI must not:

```text id="8ppc7j"
Authorize Actions
Evaluate Permissions
Generate Filesystem Operations
```

IPC boundaries should remain thin and explicit.

---

# 8. Human UI Integrity Review

**Classification: INVARIANT**

Before merging a UI change, reviewers must verify:

---

## Clarity

Can a first-time user understand the screen in under ten seconds?

Is the purpose obvious?

Is the current state visible?

---

## Navigation

Does the layout remain stable?

Are controls located where users expect them?

Has navigation depth been minimized?

---

## Actionability

Is the next action obvious?

Are actions located near the information they affect?

Are destructive actions clearly distinguished?

---

## Feedback

Are loading states visible?

Are empty states explained?

Do errors explain:

```text id="h9ldxv"
What happened?
Why?
What next?
```

---

## Accessibility

Is information understandable without relying solely on color?

Are icons paired with text?

Is typography readable?

---

# Design Test

Before merging any UI change ask:

```text id="djlwmf"
Can a first-time user understand this screen in under 10 seconds?

Can a user locate a feature without documentation?

Does the layout remain stable during normal use?

Is the next action obvious?

Does the interface reduce work instead of creating it?
```

If the answer is no, simplify the design.

---

# Final Principle

Good interfaces reduce uncertainty.

The user should spend their mental energy completing work, not understanding the interface.
