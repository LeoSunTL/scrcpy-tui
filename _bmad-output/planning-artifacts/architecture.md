---
stepsCompleted: [1, 2, 3]
inputDocuments: ['planning-artifacts/prds/prd-adbt-2026-05-25/prd.md']
workflowType: 'architecture'
project_name: 'adbt'
user_name: 'Leosu'
date: '2026-05-25'
---

# Architecture Decision Document

_This document builds collaboratively through step-by-step discovery. Sections are appended as we work through each architectural decision together._

## Project Context Analysis

### Requirements Overview

**Functional Requirements:**

18 FRs across 5 feature areas (logcat streaming removed from scope):

| Area | FRs | Architectural Impact |
|------|-----|---------------------|
| Device Book & Connection | FR-1 to FR-7 | Config I/O, process spawning, USB detection |
| Layout & Navigation | FR-8 to FR-10 | Persistent split-pane rendering, keybinding dispatch |
| File Explorer | FR-15 to FR-18 | Dual filesystem abstraction (host + device via adb), transfer progress |
| Command Mode | FR-19 to FR-20 | Shell execution with output capture, cancellation |
| Session Lifecycle | FR-21 to FR-22 | State machine (2 states), scrcpy process lifecycle binding |

**Non-Functional Requirements:**

- **Responsiveness**: TUI must remain responsive while executing adb commands. All adb operations are request/response — no streaming workloads.
- **Crash safety**: Config writes must be atomic (write-to-temp-then-rename). Zombie child processes reaped on any exit path.
- **Predictability**: No-auto-actions principle — a design rule enforced by API design and review, not architectural infrastructure.
- **Config simplicity**: TOML flat files, hand-editable, no schema migration for v1.
- **Single-device constraint**: One scrcpy session at a time.

**Scale & Complexity:**

- Primary domain: Terminal UI with on-demand process execution (Rust)
- Complexity level: Low-medium — fire-command-get-result pattern, one long-lived child process (scrcpy), no streaming
- Estimated architectural components: 4-6

### Technical Constraints & Dependencies

- **Runtime**: Rust — confirmed in decision log
- **TUI framework**: ratatui — synchronous rendering
- **Async runtime**: tokio — for non-blocking adb command execution; no streaming workloads simplifies the model
- **Config format**: TOML — Rust-native parsing via `toml` crate
- **External processes**: scrcpy (GUI window, long-lived), adb (CLI, request/response)
- **Platform**: Linux/macOS/Windows — filesystem paths, shell quoting, and process spawning vary. Developed on Windows.
- **ADB server dependency**: scrcpy and all adb commands require a running ADB server. The TUI does not manage the ADB server lifecycle.

### Cross-Cutting Concerns Identified

1. **State ownership & cascading invalidation** — scrcpy death is the primary state transition. All companion features depend on "scrcpy is alive." When it exits, all become invalid simultaneously. The architecture needs a mechanism (pub/sub, observer) so every component can react coherently, not just receive an error enum.
2. **ADB as unreliable transport** — ADB connections drop, devices sleep, commands hang. This is a background condition, not a category of error. The architecture needs timeout policies for adb commands and UI that degrades gracefully rather than collapsing on transport failure.
3. **Process lifecycle management** — scrcpy is the only long-lived child process. The TUI must detect its exit reliably and trigger state transition. Short-lived adb commands must be cancellable.
4. **Device context threading** — every adb subcommand needs `-s <serial>`. The current device serial must be available throughout the system without passing it manually at every call site.
5. **scrcpy interface coupling** — the TUI depends on scrcpy's CLI flags and exit behavior, which it doesn't control. An adapter layer contains version drift to one module.
6. **Platform variance** — process signals, path handling, terminal behavior, and adb binary locations differ across OS. Needs platform abstraction early, especially given Windows-first development.
7. **Graceful shutdown** — on TUI exit, scrcpy must be signaled to close (or its death detected), terminal state must be restored (panic hook for raw-mode corruption), config must not be half-written.
8. **No-auto-actions** — design principle, not architectural infrastructure. Enforced by API design (explicit params, no default-true action flags) and code review.

## Starter Template Evaluation

### Primary Technology Domain

Rust TUI CLI application — keyboard-driven terminal interface with async process management

### Starter Options Considered

| Template | Async | Event System | Verdict |
|----------|-------|-------------|---------|
| Hello World | No | No | Too minimal |
| Simple | No | No | No async |
| Simple Async | Yes | No | No event routing |
| Event Driven | No | Yes | Sync — blocks on adb commands |
| Event Driven Async | Yes | Yes | Channel events + tokio — matches our pattern |
| Component | No | Component | Sync, no async |

### Selected Starter: ratatui Event Driven Async Template

**Rationale for Selection:**
- Channel-based event dispatch via mpsc — maps directly to our pub/sub needs for state invalidation and device context
- tokio runtime for non-blocking adb command execution
- AppEvent enum designed for extension with custom events (scrcpy exit, adb response, config changed, etc.)
- Clean separation: app.rs (state+logic), event.rs (events), ui.rs (rendering), main.rs (entry)

**Initialization Command:**

```bash
cargo generate ratatui/templates --template event-driven-async
```

**Architectural Decisions Provided by Starter:**

**Language & Runtime:**
Rust with tokio async runtime (v1.52.x). crossterm as terminal backend.

**Error Handling:**
color_eyre for error reporting. Will be extended with domain-specific error types for ADB/scrcpy failures.

**Event Architecture:**
mpsc channel-based event dispatch. AppEvent enum extensible for custom events (ScrcpyExited, AdbResponse, ConfigChanged, etc.).

**Code Organization:**
- `app.rs` — Application state and logic
- `event.rs` — Event handling and dispatch
- `ui.rs` — Rendering
- `main.rs` — Entry point and runtime setup

**What We Build On Top:**
- Process management layer (scrcpy lifecycle, adb command execution)
- Config I/O module (TOML read/write with atomic writes)
- Platform abstraction layer
- State machine (device book ↔ companion mode)
- Device context (current serial threading)

**Note:** Project initialization using this command should be the first implementation story.
