---
title: scrcpy-tui
status: final
created: 2026-05-25
updated: 2026-05-25
---

# PRD: scrcpy-tui

## 0. Document Purpose

PRD for scrcpy-tui, a keyboard-driven TUI companion for scrcpy. Written for the builder (Leosu) and any future contributor. Features are grouped by theme; FRs are globally numbered for stable references downstream. Assumptions are tagged inline `[ASSUMPTION: ...]` and indexed in §9.

## 1. Vision

scrcpy-tui is the companion tool that makes scrcpy a complete developer workstation. Scrcpy handles the screen mirror; scrcpy-tui handles everything else — connection management, device operations, file transfer, and ad-hoc commands. Pick a device from your device book, scrcpy launches with your saved flags, work with companion tools alongside the mirror, close scrcpy when done. One flow, one tool.

The product is opinionated: it only works when scrcpy is running. No standalone ADB mode, no multi-device support, no auto-actions. The user is always the operator.

## 2. Target User

### 2.1 Primary Persona

App developer working on Android, daily-driving scrcpy to interact with a single device. Comfortable with terminal tools, vim keybindings, and config files. Wants to stop juggling multiple terminals (scrcpy, adb shell) and do it all from one TUI.

### 2.2 Jobs To Be Done

- Connect to a device and start scrcpy without remembering IPs or typing flags
- Install APKs and push/pull files without leaving the TUI
- Run ad-hoc adb commands without opening another terminal

### 2.3 Non-Users (v1)

- QA teams managing device farms (multi-device not supported)
- CI/CD pipelines (use adb directly)
- Non-technical users (keyboard-driven TUI, no mouse-first UI)

### 2.4 Key User Journeys

**UJ-1. Developer connects to a known device and starts working.**

Developer opens scrcpy-tui. Device book panel shows saved devices with aliases. Presses `j`/`k` to select "Pixel 8 desk", presses Enter. Scrcpy launches with saved flags (`--no-audio --max-size 720 --tcpip=192.168.1.50:5555 --kill-adb-on-close`). TUI transitions to companion mode. Developer works with scrcpy in the adjacent window, TUI shows device tools alongside. Presses `q` in scrcpy to close. TUI returns to device book.

**UJ-2. Developer connects to a new device for the first time.**

Developer opens scrcpy-tui. No matching device in book. Types `:connect 192.168.1.100:5555`. Connection succeeds. TUI prompts "Save to device book?" with editable alias field. Developer types "Galaxy S24 lab", presses Enter. Scrcpy launches. Device is now in the book for next time.

**UJ-3. Developer pushes a file to the device.**

Scrcpy is running. Developer navigates to file explorer panel, browses host filesystem to find the file. Selects it, presses `p` to push to device. Progress indicator shows in main area. File appears on device.

**UJ-4. Developer installs an APK build.**

Scrcpy is running. Developer navigates to file explorer panel, browses host filesystem to the APK output directory. Selects `app-debug.apk`. Presses Enter to install. Scrcpy window shows the app appearing on device. Done.

## 3. Glossary

- **Device Book** — TOML config file storing saved devices with aliases, connection info, and scrcpy flag presets. Located at `~/.config/scrcpy-tui/devices.toml`.
- **Session** — The period when scrcpy is running and the TUI is in companion mode.
- **Companion Mode** — TUI state after scrcpy launches; panels show device operations and tools.
- **Device Entry** — A single record in the Device Book: alias, ip, port, scrcpy flags.
- **Command Mode** — Vim-style `:` prompt for executing ad-hoc shell commands against the active device.
- **Kill List** — Features explicitly excluded from the product.

## 4. Features

### 4.1 Device Book and Connection Management

**Description:** The front door of the product. A persisted, hand-editable list of saved devices. Each entry has an alias, IP:port, and scrcpy flags. Selection launches scrcpy with the configured flags. New devices can be connected manually via command mode and saved to the book. USB devices are auto-detected on startup. Realizes UJ-1, UJ-2.

**Functional Requirements:**

#### FR-1: Display device book

The system displays all saved Device Entries in the sidebar panel, showing alias and connection status indicator.

**Consequences:**
- Device entries are listed in the order they appear in the config file
- Each entry shows alias and a visual indicator of connection state (connected/available/unreachable)

#### FR-2: Connect and launch scrcpy from device book

The user can select a Device Entry and launch scrcpy with that entry's saved flags, including `--tcpip` for wireless connection and `--kill-adb-on-close` for cleanup.

**Consequences:**
- Scrcpy launches as a separate GUI window adjacent to the TUI
- TUI transitions to companion mode
- When scrcpy exits, TUI returns to device book view
- `--kill-adb-on-close` ensures ADB connection is cleaned up on scrcpy exit

#### FR-3: Save new device to book

After a successful `:connect` command, the system prompts the user to save the device with an editable alias and optional scrcpy flags.

**Consequences:**
- New entry is appended to the device book config file
- Entry is immediately visible in the device book panel

#### FR-4: Edit device book entry

The user can edit any Device Entry's alias, IP:port, and scrcpy flags from within the TUI.

**Consequences:**
- Changes are written to the config file immediately
- Device book panel reflects changes immediately

#### FR-5: Delete device book entry

The user can remove a Device Entry from the book.

**Consequences:**
- Entry removed from config file and panel
- Confirmation required before deletion

#### FR-6: USB device auto-detection

On startup, the system runs `adb devices` and displays any USB-attached devices in the device book panel alongside saved entries.

**Consequences:**
- USB devices show model name and serial
- If a USB device matches a saved Device Entry (by serial), the alias is shown instead
- USB devices can be selected to launch scrcpy just like book entries

#### FR-7: Scrcpy pre-launch checklist

Before launching scrcpy, the system verifies: device is reachable, scrcpy binary is installed, ADB server is running.

**Consequences:**
- If any check fails, the user sees a clear error message before scrcpy launch is attempted
- No silent failures or blank windows

### 4.2 Persistent Layout and Navigation

**Description:** Lazygit-style split layout — left sidebar (1/3) with stacked panels, right main area (2/3) for context-sensitive content. Navigation via `h`/`l` between panels, `1`-`5` to jump, `j`/`k` within panels. No screen switching — everything visible, everything one keypress away.

**Functional Requirements:**

#### FR-8: Persistent split layout

The system renders a split layout: left sidebar with stacked panels (Device Book, File Explorer, App Info) and right main area for detail content.

**Consequences:**
- Layout is always visible; no full-screen switches
- Sidebar panels are stacked vertically; active panel is highlighted
- Main area content changes based on active sidebar panel and selection

#### FR-9: Keyboard navigation

The user navigates between panels with `h`/`l` (or `1`-`5` number keys), and within panels with `j`/`k`.

**Consequences:**
- All navigation is keyboard-driven
- Default keybindings follow vim conventions

#### FR-10: Configurable keybindings

All keybindings are user-configurable via a config file at `~/.config/scrcpy-tui/keybindings`.

**Consequences:**
- Config file is plain text and hand-editable
- Defaults follow vim/lazygit conventions

### 4.3 File Explorer

**Description:** Two-panel file browser showing host filesystem (left tab) and device filesystem (right tab). Push, pull, and delete files. APK install via select-and-push.

**Functional Requirements:**

#### FR-15: Browse device filesystem

The user can browse the connected device's filesystem in the main area.

**Consequences:**
- Directory listing with file sizes and permissions
- Navigate with `j`/`k`, enter directories with `l`, go up with `h`

#### FR-16: Browse host filesystem

The user can browse the host PC's filesystem in the main area.

**Consequences:**
- Same navigation as device browser
- Starting directory configurable or defaults to home

#### FR-17: Push and pull files

The user can push a selected host file to the device, or pull a selected device file to the host.

**Consequences:**
- Push uses `adb push`; pull uses `adb pull`
- Progress indicator for transfers
- Destination path is configurable or defaults to current directory on the other side

#### FR-18: Install APK from host

The user can select a `.apk` file on the host and install it on the device.

**Consequences:**
- Uses `adb install` (or `adb install -r` for reinstall)
- Scrcpy window provides visual confirmation of installation
- Success/failure shown in TUI

### 4.4 Command Mode

**Description:** Vim-style `:` prompt for executing ad-hoc shell commands against the active device. The escape hatch for anything the TUI doesn't have a dedicated panel for.

**Functional Requirements:**

#### FR-19: Enter command mode

The user presses `:` to open a command prompt at the bottom of the TUI.

**Consequences:**
- Prompt accepts any shell command
- Active device serial is available as context (commands run against connected device)
- Enter executes, Esc cancels

#### FR-20: Execute shell command

The system executes the entered command and displays output in the main area.

**Consequences:**
- Commands run via the host shell with device serial available as environment variable
- Output is displayed in a scrollable buffer
- Long-running commands can be cancelled

### 4.5 Scrcpy Session Lifecycle

**Description:** The TUI only operates when scrcpy is running. Scrcpy manages the connection; the TUI rides along. No standalone ADB mode.

**Functional Requirements:**

#### FR-21: Scrcpy-or-nothing

The TUI enters companion mode only when scrcpy is running. When scrcpy exits, the TUI returns to the device book view.

**Consequences:**
- No features are available without an active scrcpy session
- Scrcpy window runs alongside the TUI, not inside it
- Scrcpy exit triggers TUI state transition back to device selection

#### FR-22: No auto-actions

The system never takes action automatically on behalf of the user. The only passive behavior is status indication (showing connected/disconnected state when it changes).

**Consequences:**
- No auto-reconnect, no auto-save, no auto-anything
- Status changes are displayed, not acted upon

## 5. Non-Goals (Explicit)

- Multi-device or multi-session support — single device only
- Wireless pairing (`adb pair`) — `adb connect ip:port` is the real workflow
- Performance monitoring — fights scrcpy for ADB bandwidth
- CI/CD scripting — use adb directly
- Intent tester — use command mode or terminal
- Port forwarding — setup task, not a session companion feature
- Device reboot controls — rare, kills scrcpy session
- Wi-Fi toggle — dangerous over wireless connection
- Screen on/off toggle — scrcpy has MOD+o
- Backup/restore — not our job
- Cloud sync or sharing infrastructure — the config file is the sharing mechanism

## 6. MVP Scope

### 6.1 In Scope

- Device book with TOML flat file format
- Direct wireless connect (`adb connect ip:port`)
- USB auto-detection
- Scrcpy launch with per-device saved flags
- Lazygit-style persistent split layout
- Two-panel file explorer (host + device)
- APK install from host
- Vim-style `:` command mode
- Scrcpy pre-launch checklist
- Configurable keybindings
- No-auto-actions principle enforced

### 6.2 Out of Scope for MVP

- Per-device scrcpy preset profiles (beyond basic flags in device book) — deferred to v2
- File explorer + scrcpy recording correlation — deferred to v2
- User script shortcuts (F-key bindings to scripts) — deferred to v2, command mode covers the need
- Easy config discovery (show config path) — trivial, can add anytime

## 7. Success Metrics

**Primary**
- **SM-1**: Developer uses scrcpy-tui daily for device interaction instead of raw terminal. Validates FR-1 through FR-10, FR-15 through FR-22.

**Counter-metrics**
- **SM-C1**: Time spent configuring the tool — should not exceed the time it saves. If device book setup feels like overhead, the UX is wrong.

## 8. Open Questions

1. TUI framework choice in Rust — ratatui is the standard; confirm or choose alternative?
2. Config file format for device book — TOML (Rust-native, easy parsing). Resolved.
3. File explorer default start directory on host — home directory or last-used directory? `[ASSUMPTION: home directory]`

## 9. Assumptions Index

- §4.1 FR-3 — `:connect` command triggers save prompt `[ASSUMPTION: user wants to save most new connections]`
- §4.3 FR-17 — Push/pull default destination is current directory on the other side `[ASSUMPTION: most file operations are between parallel directories]`
- §8 Q3 — Host file explorer starts at home directory `[ASSUMPTION: most APKs are in build dirs under home]`
