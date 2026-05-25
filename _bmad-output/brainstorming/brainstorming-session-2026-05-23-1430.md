---
stepsCompleted: [1, 2, 3, 4]
session_active: false
workflow_completed: true
inputDocuments: []
session_topic: 'Enhanced adbt feature ideation — rewrite of reference adbt with pain-point fixes'
session_goals: 'Feature list with explanations for developers and QA engineers; fix reference product pain points'
selected_approach: 'progressive-flow'
techniques_used: ['SCAMPER', 'Mind Mapping', 'Role Playing', 'Solution Matrix']
ideas_generated: []
context_file: ''
---

# Brainstorming Session Results

**Facilitator:** Leosu
**Date:** 2026-05-23

## Session Overview

**Topic:** Feature ideas for an enhanced rewrite of the reference adbt (Go + Bubble Tea TUI for ADB), targeting developers and QA engineers as primary users.

**Goals:** Produce a feature list with clear explanations that fixes pain points in the reference product and goes meaningfully beyond it.

### Context Guidance

Reference product (SakshhamTheCoder/adbt v0.1.0) key pain points identified:
- Bare-bones scrcpy integration (no flags, no recording)
- No input simulation (tap/swipe/text)
- No screenshot/screenrecord
- No backup/restore
- No process/package listing or top-like view
- No logcat buffer selection or format options
- No clipboard read/write
- No notification reader
- No config persistence
- No multi-device batch operations
- No WiFi connect after pairing
- Each ADB action spawns a new process (no connection pooling)

### Session Setup

Session focuses on generative feature ideation with a developer/QA audience in mind.

### Architectural Principle

**Scrcpy is the main character.** The TUI is the orchestrator/companion. Scrcpy opens as its own GUI window side-by-side with the TUI. The TUI doesn't compete for screen space — it orchestrates scrcpy and fills in everything scrcpy doesn't do.

## Seed Ideas

**[Network #1]**: Direct Wireless Connect + Scrcpy Lifecycle
_Concept_: `adb connect ip:port` as first-class flow. Saved connection history. Scrcpy integration with full flag control — `--tcpip` for auto-connect, `--kill-adb-on-close` for cleanup, `--no-audio`, `--max-size`, `--record`, etc. The "connect → scrcpy with flags → close → clean disconnect" lifecycle is one smooth flow.
_Novelty_: Reference product's scrcpy is a dumb launcher. Surfacing scrcpy's full flag set through a TUI form/preset system, combined with direct `adb connect`, turns a 3-tool manual dance into one managed workflow.

**[Network #2]**: Device Book / Connection History
_Concept_: A persisted, user-editable list of saved devices — each entry has IP:port, alias/label (e.g. "Pixel 8 desk"), optional metadata. One-key scrcpy into any device. Auto-populated from past connections but manually editable. Stored as simple file (TOML/YAML) so it's versionable and shareable across a team.
_Novelty_: Reference product has zero persistence. A device book turns the TUI from "you need to know the IP" into "pick your device and go." Team-shareable config means a QA lead can curate the device fleet list and everyone gets it.

**[Device Mgmt #3]**: APK Sideload
_Concept_: Install APKs from host PC to active device while scrcpy runs in the adjacent window. Pick local .apk, push + install in one action. Scrcpy gives instant visual confirmation.
_Novelty_: Scrcpy as live visual feedback — you see the app appear. Reference buries install in a screen you navigate to; here it's a quick companion action.

**[Device Mgmt #4]**: Two-Way File Explorer
_Concept_: Browse device filesystem while scrcpy runs alongside. Pull/push/delete. Changes reflected live in the scrcpy window — delete a file, see it disappear; push a photo, see it in gallery.
_Novelty_: Scrcpy as live visual feedback makes file operations tangible instead of blind.

**[Device Mgmt #5]**: Live Log Streaming
_Concept_: Stream logcat while scrcpy runs in adjacent window. Tap around on the device, watch logs correlate in real-time. Filter by level/tag/package. Save snapshots. Two-window setup gives full terminal for logs, full screen for device.
_Novelty_: This is exactly how devs work manually today (two terminals), but we make it one-click.

## SCAMPER Expansion — Phase 1

### Revised Architectural Principle (from S-Substitute discussion)

**Scrcpy-or-nothing.** The TUI only works when scrcpy is running. Every feature exists to serve the scrcpy session. scrcpy manages the connection lifecycle; we ride along. No standalone ADB mode. The product IS a scrcpy companion.

Language choice deferred to architecture phase — Go vs Rust is a productivity decision, not a performance one, since scrcpy requires the ADB server daemon.

### S — Substitute

**[Navigation #6]**: Lazygit-Style Persistent Layout
_Concept_: Replace the reference's screen-by-screen navigation with a lazygit-style split layout — left sidebar (1/3) with stacked panels (Device Book, Device Info, File Explorer, Logcat, App Manager), right main area (2/3) for context-sensitive content. Navigation via `h`/`l` between panels, `1`-`5` to jump, `j`/`k` within. No screen switching — everything visible, everything one keypress away.
_Novelty_: Reference product hides everything behind full-screen switches. Lazygit proved that persistent layout beats screen-by-screen for keyboard-driven tools.

**[Architecture #7]**: Scrcpy-Or-Nothing
_Concept_: The TUI only works when scrcpy is running. Device book → pick device → scrcpy launches → TUI becomes companion → close scrcpy → disconnect. No standalone ADB mode, no "just connect" option. Every feature exists to serve the scrcpy session. scrcpy manages the connection lifecycle; we ride along.
_Novelty_: Every other ADB tool treats screen mirroring as an afterthought. This tool is explicitly a scrcpy companion — that's the product, that's the pitch. Opinionated software sells better than "does everything" software.

### C — Combine

**[Onboarding #8]**: Device Discovery & Auto-Save
_Concept_: First-run experience that doesn't require config editing. TUI offers: (1) Manual ip:port entry — type it, connect immediately. (2) USB detection — if a USB device is plugged in, offer to connect via serial. On successful connection, prompt "Save to device book?" with editable alias. Device book is populated organically through use, not through manual file editing.
_Novelty_: Reference product requires USB first, then manual wireless pairing with PIN. We flip it — zero-config entry, automatic persistence.

**[Onboarding #9]**: USB Auto-Detection Alongside Device Book
_Concept_: On TUI launch, `adb devices` runs and any USB-attached devices appear in a "Connected Devices" section. Device book entries appear below. User picks from either list. USB devices show model name, serial, Android version. If a USB device was previously saved to the device book, show the alias instead of raw serial. Manual ip:port entry as third option for new wireless devices.
_Novelty_: Reference product treats USB and wireless as separate screens with separate flows. We unify them — both are just "pick a device and go."

**[Combine #10]**: Device Book + Scrcpy Presets
_Concept_: Each device book entry stores not just IP:port but its preferred scrcpy flags. "Pixel 8 desk" might use `--max-size 720 --no-audio`, while "Galaxy QA rack" uses `--max-size 1080 --record`. One selection fires the whole configured session.
_Novelty_: No other tool saves scrcpy flag profiles per device. Currently every scrcpy invocation is manual flag typing.

**[Combine #11]**: Logcat Auto-Save on Scrcpy Close
_Concept_: When scrcpy session ends, auto-save the logcat buffer to a timestamped file on the host. You just reproduced a bug on screen, closed scrcpy, and the logs are already saved. No manual step.
_Novelty_: Correlating "what I saw on screen" with "what the logs captured" is currently a manual, error-prone process. Auto-save makes it automatic.

**[Combine #12]**: File Explorer + Scrcpy Recording
_Concept_: When scrcpy recording is active, the file explorer auto-highlights the recording file on the host so you can find it instantly after recording.
_Novelty_: scrcpy recordings are saved to opaque paths. Surfacing the recording file in context eliminates the "where did it save" hunt.

### P — Put to Other Uses

**[P #20]**: Easy Config Discovery
_Concept_: A keyboard shortcut in the TUI that displays the device book file path (e.g. `~/.config/scrcpy-tui/devices`). No cloud sync, no sharing infrastructure — the file IS the sharing mechanism. Users can git-track it, dropbox it, or SCP it themselves. Just make it findable.
_Novelty_: Opinionated about sharing: we don't build one. The config file is plain text, version-control-friendly.

**[P #21]**: User Script Shortcuts
_Concept_: Configurable shortcut keys that execute user-defined shell scripts. QA can bind `F5` to a script that screenshots the device, `F6` to zip up logs, `F7` to a full "bug report" script. Scripts receive the active device serial and connection info as environment variables. scrcpy-tui doesn't try to guess what "reporting" means — it gives users the hooks to build their own.
_Novelty_: Every tool builds rigid reporting features that almost fit. User scripts are infinitely flexible and require zero maintenance from us. (Note: scrcpy has no native screenshot feature — only `--record` for video. Screenshots would be via `adb shell screencap` + `adb pull`, which user scripts can handle.)

### A — Adapt

**[Adapt #13]**: SSH-Config-Style Device Book
_Concept_: Device book as a flat config file (e.g. `~/.config/scrcpy-tui/devices`). Each entry is a stanza: alias, ip, port, scrcpy flags. No groups, no hierarchy. Simple to read, simple to edit, simple to share. Like `~/.ssh/config` — power users edit the file directly, everyone else uses the TUI which reads/writes the same file.
_Novelty_: Other tools use JSON/YAML config that's annoying to hand-edit. SSH config style is proven — devs already know and trust the pattern.

**[Adapt #14]**: Saved Command Snippets
_Concept_: Named, replayable `adb shell` commands stored alongside the device book. "Clear app data", "dump battery stats", "force-stop com.example.app". Quick-access menu to run any saved command while scrcpy is active.
_Novelty_: Every action in reference is ad-hoc. Snippets turn repetitive QA steps into one-key operations.

**[Adapt #15]**: No Performance Monitoring (Explicit Non-Feature)
_Concept_: Deliberately exclude real-time CPU/memory/network monitoring. Reason: reduces ADB traffic competing with scrcpy's connection, keeps the mirror stable. The tool focuses on operating, maintaining, and logging — not profiling.
_Novelty_: Every ADB tool adds a performance monitor because they can. We explicitly don't, because it fights the main character.

### M — Modify

**[Modify #16]**: Per-App Logcat Filtering
_Concept_: Select an app in the app panel, logcat auto-filters to that package. The #1 thing devs actually do with logcat — `adb logcat --pid=$(adb shell pidof com.example.app)` — made one-key.
_Novelty_: Reference product only filters by log level. Per-app filtering is the real workflow.

**[Modify #17]**: Host Filesystem Browser
_Concept_: File explorer can browse the host filesystem too, not just the device. Pick a local .apk for install, pick a local file for push — no typing paths. Two-tab browser: host | device.
_Novelty_: Reference forces you to type file paths manually. Browsing is faster and less error-prone.

**[Modify #18]**: Scrcpy Pre-Launch Checklist
_Concept_: Before launching scrcpy, quickly verify: device reachable on ip:port? scrcpy binary installed? ADB server running? Catch failures early instead of showing a blank window or cryptic error.
_Novelty_: Reference just fires scrcpy and hopes for the best. Pre-flight checks prevent the most common failure modes.

**[Modify #19]**: Persistent Logcat History
_Concept_: Logcat buffer survives across scrcpy sessions. Scroll back through logs from previous sessions. Export a time-range. Correlate "what I saw" with "what was logged" even after closing scrcpy.
_Novelty_: Reference's logcat is ephemeral — close the screen and it's gone. Persistence means logs are always available for post-mortem.

### E — Eliminate

**[E #22]**: Kill List — Features Deliberately Excluded
_Concept_: The following are NOT in scope for scrcpy-tui. They either fight the scrcpy session, don't serve the companion model, or are better done from a terminal:
- Wireless pairing (`adb pair`) — `adb connect ip:port` is the real workflow
- Performance monitoring — fights scrcpy for ADB bandwidth, not our job
- CI/CD scripting — user scripts cover this
- Intent tester — one-off commands, use terminal or user scripts
- Port forwarding — setup task, not a session companion feature
- Device reboot controls — rare, kills scrcpy session, use terminal
- Wi-Fi toggle — dangerous over wireless connection
- Screen toggle — scrcpy has MOD+o, user scripts cover wake
_Novelty_: Opinionated exclusion. Every feature must serve the scrcpy session or it doesn't ship.

### R — Reverse

**[Modify #24]**: Configurable Keybindings
_Concept_: All keybindings are user-configurable via a config file (alongside the device book, same `~/.config/scrcpy-tui/` directory). Defaults follow lazygit/vim conventions (hjkl navigation, number keys to jump panels). Power users can rebind everything. Config file is simple text, hand-editable.
_Novelty_: Reference product has hardcoded keybindings. Configurable bindings are table stakes for a keyboard-driven tool targeting developers.

**[R #23]**: No Auto-Actions — User Is Always the Operator
_Concept_: scrcpy-tui never does anything automatically on behalf of the user. No auto-reconnect, no auto-crash-highlighting, no auto-anything. The tool responds to explicit user input, period. The only passive behavior is status indication — showing connected/disconnected state when it changes — because that's information, not action.
_Novelty_: Many tools try to be "smart" and end up being unpredictable. Explicit user control is a feature, not a limitation.

---

## SCAMPER Complete — Idea Tally

**24 ideas generated across 7 SCAMPER lenses:**

| # | Category | Name |
|---|----------|------|
| 1 | Network | Direct Wireless Connect + Scrcpy Lifecycle |
| 2 | Network | Device Book / Connection History |
| 3 | Device Mgmt | APK Sideload |
| 4 | Device Mgmt | Two-Way File Explorer |
| 5 | Device Mgmt | Live Log Streaming |
| 6 | Navigation | Lazygit-Style Persistent Layout |
| 7 | Architecture | Scrcpy-Or-Nothing |
| 8 | Onboarding | Device Discovery & Auto-Save |
| 9 | Onboarding | USB Auto-Detection Alongside Device Book |
| 10 | Combine | Device Book + Scrcpy Presets |
| 11 | Combine | Logcat Auto-Save on Scrcpy Close |
| 12 | Combine | File Explorer + Scrcpy Recording |
| 13 | Adapt | SSH-Config-Style Device Book |
| 14 | Adapt | Saved Command Snippets |
| 15 | Adapt | No Performance Monitoring (Explicit Non-Feature) |
| 16 | Modify | Per-App Logcat Filtering |
| 17 | Modify | Host Filesystem Browser |
| 18 | Modify | Scrcpy Pre-Launch Checklist |
| 19 | Modify | Persistent Logcat History |
| 20 | P | Easy Config Discovery |
| 21 | P | User Script Shortcuts |
| 22 | E | Kill List (8 features deliberately excluded) |
| 23 | R | No Auto-Actions |
| 24 | Modify | Configurable Keybindings |

**Core product identity:** scrcpy-tui — a keyboard-driven TUI companion for scrcpy, for developers and QA engineers.

---

## Mind Mapping — Phase 2: Pattern Recognition

**Center node: scrcpy-tui**

```
scrcpy-tui
├── Connection & Onboarding
│   ├── Device Book (SSH-config style)
│   ├── Direct wireless connect (ip:port)
│   ├── USB auto-detection
│   ├── Auto-save to device book
│   └── Scrcpy pre-launch checklist
│
├── Scrcpy Session Lifecycle
│   ├── Per-device scrcpy presets (--max-size, --no-audio, --record, etc.)
│   ├── Scrcpy-or-nothing (no standalone mode)
│   ├── --kill-adb-on-close cleanup
│   └── Recording file surfacing
│
├── Device Operations
│   ├── Two-way file explorer (host | device tabs)
│   ├── APK sideload (visual confirmation via scrcpy)
│   └── Saved command snippets (replayable adb shell)
│
├── Observability
│   ├── Live logcat streaming
│   ├── Per-app logcat filtering
│   ├── Persistent logcat history
│   └── App/package listing
│
├── Customization & Extensibility
│   ├── User script shortcuts (F5/F6/F7)
│   ├── Configurable keybindings
│   ├── Easy config discovery
│   └── Lazygit-style persistent layout
│
└── Philosophy & Boundaries
    ├── No auto-actions (user is operator)
    ├── Kill list (8 excluded features)
    └── No performance monitoring
```

**Key pattern insights:**
- Observability is the densest branch — core value for developers
- Device Operations is intentionally thin — scrcpy handles the interaction, TUI handles the companion tasks
- Logcat auto-save (#11) removed — contradicts "no auto-actions" principle
- Cross-branch connections: recording surfacing (Lifecycle ↔ Operations), auto-save to device book (Connection ↔ Onboarding)
- Single device at a time — no multi-session support

---

## Role Playing — Phase 3: Idea Development

**Target persona: The App Developer** (single device, deep debugging, one app, scrcpy always open)

**Audience narrowing:** QA is not the primary audience. Developers are.

**[Dev #25]**: Vim-Style `:` Command Mode
_Concept_: Type `:` to enter a command line at the bottom of the TUI. Type any shell command — it executes against the active device. Active device serial is implicit. Hit Enter to run, Esc to cancel. Like vim's command mode but for device operations.
_Novelty_: Replaces a dedicated "snippets" system with the simplest possible interface. No saved commands, no menu — just type what you need. Vim users already know the pattern. Future: `:w` shortcuts for saved commands if anyone asks, but not day one.

**Replaces idea #14** (Saved Command Snippets) — simpler, more flexible, less to build.

---

## Solution Matrix — Phase 4: Action Planning

| Pain Point | Feature(s) That Fix It |
|---|---|
| Bare-bones scrcpy (no flags, no recording) | #1 Scrcpy Lifecycle, #10 Device Book + Scrcpy Presets |
| No input simulation | scrcpy handles this natively |
| No screenshot/screenrecord | #21 User Scripts, #12 Recording surfacing |
| No backup/restore | Kill list — not our job |
| No process/package listing | #25 `:` command mode |
| No logcat buffer/format options | #5 Live Log Streaming, #16 Per-App Filtering, #19 Persistent History |
| No clipboard read/write | #25 `:` command mode |
| No notification reader | #25 `:` command mode |
| No config persistence | #2 Device Book, #13 SSH-config-style, #24 Configurable Keybindings |
| No multi-device batch | Kill list — single device only |
| No WiFi connect after pairing | #1 Direct Wireless Connect |
| Each ADB action spawns new process | Architectural — defer to implementation |

**Result:** No coverage gaps. Every pain point is either solved, explicitly killed, or deferred to architecture.

---

## All Techniques Complete — Final Idea Tally

**23 active ideas** (24 generated, #11 removed, #14 replaced by #25):

| # | Category | Name | Status |
|---|----------|------|--------|
| 1 | Network | Direct Wireless Connect + Scrcpy Lifecycle | Active |
| 2 | Network | Device Book / Connection History | Active |
| 3 | Device Mgmt | APK Sideload | Active |
| 4 | Device Mgmt | Two-Way File Explorer | Active |
| 5 | Device Mgmt | Live Log Streaming | Active |
| 6 | Navigation | Lazygit-Style Persistent Layout | Active |
| 7 | Architecture | Scrcpy-Or-Nothing | Active |
| 8 | Onboarding | Device Discovery & Auto-Save | Active |
| 9 | Onboarding | USB Auto-Detection Alongside Device Book | Active |
| 10 | Combine | Device Book + Scrcpy Presets | Active |
| 11 | Combine | Logcat Auto-Save on Scrcpy Close | Removed — contradicts no-auto-actions |
| 12 | Combine | File Explorer + Scrcpy Recording | Active |
| 13 | Adapt | SSH-Config-Style Device Book | Active |
| 14 | Adapt | Saved Command Snippets | Replaced by #25 |
| 15 | Adapt | No Performance Monitoring | Active |
| 16 | Modify | Per-App Logcat Filtering | Active |
| 17 | Modify | Host Filesystem Browser | Active |
| 18 | Modify | Scrcpy Pre-Launch Checklist | Active |
| 19 | Modify | Persistent Logcat History | Active |
| 20 | P | Easy Config Discovery | Active |
| 21 | P | User Script Shortcuts | Active |
| 22 | E | Kill List (8 features excluded) | Active |
| 23 | R | No Auto-Actions | Active |
| 24 | Modify | Configurable Keybindings | Active |
| 25 | Dev | Vim-Style `:` Command Mode | Active (replaces #14) |

---

## Idea Organization and Prioritization

### Thematic Organization

**Connection & Startup:** #1, #2, #7, #8, #9, #10, #13, #18
**Device Operations:** #3, #4, #12, #17, #25
**Observability:** #5, #16, #19
**Navigation & Layout:** #6
**Customization:** #20, #21, #24
**Philosophy (non-negotiable):** #15, #22, #23

### Prioritization

**Tier 1 — Must-have (product doesn't exist without these):**

| # | Name | Why |
|---|------|-----|
| 6 | Lazygit-Style Persistent Layout | The frame everything lives in |
| 7 | Scrcpy-Or-Nothing | Architectural principle |
| 1 | Direct Wireless Connect + Scrcpy Lifecycle | Core flow — pick device, scrcpy launches, work, close, clean up |
| 2 | Device Book / Connection History | Front door — pick and go, no memorizing IPs |
| 13 | SSH-Config-Style Device Book | Format that makes #2 hand-editable and shareable |
| 8 | Device Discovery & Auto-Save | Populate device book organically through use |
| 9 | USB Auto-Detection | Many devs still plug in USB first |
| 3 | APK Sideload | Daily operation during app development |
| 23 | No Auto-Actions | Guides every implementation decision |

**Tier 2 — Core features (product is bare without these):**

| # | Name | Why |
|---|------|-----|
| 10 | Device Book + Scrcpy Presets | Per-device flag profiles |
| 5 | Live Log Streaming | Developer's primary observability tool |
| 16 | Per-App Logcat Filtering | #1 thing devs actually do with logcat |
| 18 | Scrcpy Pre-Launch Checklist | Catch failures before blank window |

**Tier 3 — Good to have (product is solid without, better with):**

| # | Name | Why |
|---|------|-----|
| 25 | Vim-Style `:` Command Mode | Escape hatch for edge cases |
| 4 | Two-Way File Explorer | Useful but not daily for most devs |
| 17 | Host Filesystem Browser | Convenience for picking local files |
| 19 | Persistent Logcat History | Post-mortem capability |
| 12 | File Explorer + Scrcpy Recording | Nice correlation, not essential |
| 24 | Configurable Keybindings | Power user feature |
| 20 | Easy Config Discovery | Discoverability, not critical |
| 21 | User Script Shortcuts | Extensibility, not critical |
| 22 | Kill List | Documentation |
| 15 | No Performance Monitoring | Documentation |

### Session Summary

**Product:** scrcpy-tui — a keyboard-driven TUI companion for scrcpy, for app developers.

**Core loop:** Pick device from device book → scrcpy launches with saved flags → work with companion tools (logcat, files, APK install, `:` commands) → close scrcpy → clean disconnect.

**Architecture:** Single device at a time. Lazygit persistent layout. SSH-config-style flat files. No auto-actions. scrcpy manages connection lifecycle.

**Techniques used:** SCAMPER → Mind Mapping → Role Playing → Solution Matrix

**Ideas generated:** 25 (23 active, 1 removed, 1 replaced)
