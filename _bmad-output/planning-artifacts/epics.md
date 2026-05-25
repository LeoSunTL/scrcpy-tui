---
stepsCompleted: [1, 2, 3]
inputDocuments:
  - planning-artifacts/prds/prd-adbt-2026-05-25/prd.md
  - planning-artifacts/architecture.md
---

# scrcpy-tui - Epic Breakdown

## Overview

This document provides the complete epic and story breakdown for scrcpy-tui, decomposing the requirements from the PRD and Architecture requirements into implementable stories.

## Requirements Inventory

### Functional Requirements

FR-1: Display device book — Show all saved Device Entries in the sidebar panel with alias and connection status indicator
FR-2: Connect and launch scrcpy from device book — Select a Device Entry and launch scrcpy with saved flags, transition to companion mode
FR-3: Save new device to book — After `:connect` success, prompt to save device with editable alias and optional scrcpy flags
FR-4: Edit device book entry — Edit alias, IP:port, and scrcpy flags from within the TUI; changes persist immediately
FR-5: Delete device book entry — Remove a Device Entry with confirmation before deletion
FR-6: USB device auto-detection — On startup, run `adb devices` and display USB-attached devices alongside saved entries
FR-7: Scrcpy pre-launch checklist — Before launch, verify device reachable, scrcpy binary installed, ADB server running
FR-8: Persistent split layout — Left sidebar (1/3) with stacked panels, right main area (2/3) for context-sensitive content; always visible
FR-9: Keyboard navigation — `h`/`l` between panels, `1`-`4` to jump, `j`/`k` within panels; vim conventions
FR-10: Configurable keybindings — User-configurable keybindings via config file at `~/.config/scrcpy-tui/keybindings`; hand-editable plain text
FR-15: Browse device filesystem — Browse connected device filesystem with directory listing, file sizes, permissions; `j`/`k`/`h`/`l` navigation
FR-16: Browse host filesystem — Browse host PC filesystem; same navigation as device browser; starting dir configurable or home
FR-17: Push and pull files — Push host file to device (`adb push`) or pull device file to host (`adb pull`); progress indicator; configurable destination
FR-18: Install APK from host — Select `.apk` on host and install on device via `adb install`; success/failure shown in TUI
FR-19: Enter command mode — Press `:` to open command prompt at bottom; accept any shell command; Enter executes, Esc cancels
FR-20: Execute shell command — Execute command via host shell with device serial as environment variable; scrollable output buffer; cancellable
FR-21: Scrcpy-or-nothing — TUI enters companion mode only when scrcpy is running; scrcpy exit returns to device book view
FR-22: No auto-actions — System never takes action automatically; only passive status indication of state changes

### NonFunctional Requirements

NFR-1: Responsiveness — TUI must remain responsive while executing adb commands; all adb operations are request/response
NFR-2: Crash safety — Config writes must be atomic (write-to-temp-then-rename); zombie child processes reaped on any exit path
NFR-3: Predictability — No-auto-actions principle enforced by API design (explicit params, no default-true action flags) and code review
NFR-4: Config simplicity — TOML flat files, hand-editable, no schema migration for v1
NFR-5: Single-device constraint — One scrcpy session at a time
NFR-6: Platform support — Linux/macOS/Windows; developed on Windows first; platform abstraction for process signals, path handling, terminal behavior, adb binary locations

### Additional Requirements

- Starter template: `cargo generate ratatui/templates --template event-driven-async` — must be first implementation story
- Process management layer — scrcpy lifecycle (spawn, detect exit, signal), adb command execution (request/response, cancellable, timeout)
- Config I/O module — TOML read/write with atomic writes (write-to-temp-then-rename)
- Platform abstraction layer — abstract process signals, path handling, shell quoting, adb binary location across OS
- State machine — two states (device book mode ↔ companion mode); scrcpy process lifecycle drives transition
- Device context — current device serial available system-wide without manual passing at every call site
- Event architecture — mpsc channel-based dispatch; AppEvent enum extensible for custom events (ScrcpyExited, AdbResponse, ConfigChanged)
- Error handling — color_eyre base, extended with domain-specific error types for ADB/scrcpy failures
- Cross-cutting: State ownership & cascading invalidation — pub/sub mechanism so every component reacts coherently to scrcpy death
- Cross-cutting: ADB as unreliable transport — timeout policies for adb commands, graceful UI degradation on transport failure
- Cross-cutting: Process lifecycle management — detect scrcpy exit reliably; short-lived adb commands must be cancellable
- Cross-cutting: scrcpy interface coupling — adapter layer contains version drift to one module
- Cross-cutting: Graceful shutdown — signal scrcpy to close on TUI exit, restore terminal state (panic hook for raw-mode corruption), no half-written config

### FR Coverage Map

FR-1: Epic 2 - Display device book
FR-2: Epic 2 - Connect and launch scrcpy from device book
FR-3: Epic 2 - Save new device to book
FR-4: Epic 2 - Edit device book entry
FR-5: Epic 2 - Delete device book entry
FR-6: Epic 2 - USB device auto-detection
FR-7: Epic 2 - Scrcpy pre-launch checklist
FR-8: Epic 1 - Persistent split layout
FR-9: Epic 1 - Keyboard navigation
FR-10: Epic 1 - Configurable keybindings
FR-15: Epic 3 - Browse device filesystem
FR-16: Epic 3 - Browse host filesystem
FR-17: Epic 3 - Push and pull files
FR-18: Epic 3 - Install APK from host
FR-19: Epic 3 - Enter command mode
FR-20: Epic 3 - Execute shell command
FR-21: Epic 2 - Scrcpy-or-nothing
FR-22: Epic 2 - No auto-actions

---

## Epic 1: Project Scaffold & Core TUI Shell

The app launches, renders the persistent split layout, responds to keyboard navigation, and has the event loop, config I/O, state machine, and device context infrastructure in place. No features yet — but the skeleton that every feature builds on is solid.

**FRs covered:** FR-8, FR-9, FR-10
**Also delivers:** Starter template init, mpsc event architecture, AppEvent enum, state machine (device book ↔ companion), device context threading, config I/O module (TOML read/write + atomic writes), platform abstraction layer, error handling foundation (color_eyre + domain types), graceful shutdown (panic hook, terminal restore)

### Story 1-1: project-init

**Title:** Initialize project from ratatui async template and establish module structure

**User Story:** As a developer, I want the project scaffolded from the ratatui event-driven-async template with our extended module structure, so I have a solid foundation to build features on.

**Acceptance Criteria:**

```gherkin
Given the project directory is empty
When the developer runs `cargo generate ratatui/templates --template event-driven-async` with project name "adbt"
Then the project compiles with `cargo build` without errors
And `cargo run` launches a TUI that renders and responds to q to quit
And the Cargo.toml contains ratatui 0.30, crossterm 0.29, tokio, color_eyre, toml, serde, and directories crates
And the following module stubs exist under src/: app.rs, event.rs, ui.rs, main.rs
And edition = "2024" is set in Cargo.toml
```

**Technical Notes:**
- Update template's crossterm from 0.28 to 0.29 with `features = ["crossterm_0_29"]` on ratatui
- Add `toml = "1.1"`, `serde = { version = "1", features = ["derive"] }`, `directories = "6"` to dependencies
- MSRV: 1.86.0 (required by ratatui 0.30)

---

### Story 1-2: config-io

**Title:** Config I/O module with TOML read/write and atomic writes

**User Story:** As a developer, I want a config module that reads and writes TOML files atomically, so device book and keybinding data is always persisted safely.

**Acceptance Criteria:**

```gherkin
Given a TOML config file at the platform-appropriate config directory
When the app reads the config file
Then the file is deserialized into the appropriate Rust struct

Given a config struct with modified data
When the app writes the config
Then the file is written to a temp file first, then atomically renamed
And if the write fails, the original file is untouched

Given the config directory does not exist
When the app first runs
Then the config directory is created and default config files are written

Given a malformed TOML config file
When the app attempts to read it
Then a clear error is returned and the app does not crash
```

**Technical Notes:**
- Config directory: use `directories` crate for platform resolution (XDG on Linux, AppData on Windows, etc.)
- Atomic write: write to temp file in same directory, then `std::fs::rename`
- NFR-2: crash safety depends on this module being correct
- NFR-4: TOML flat files, hand-editable

---

### Story 1-3: event-architecture

**Title:** Extend AppEvent enum and event handler for domain events

**User Story:** As a developer, I want the event architecture extended with domain-specific events, so all components can communicate through a unified event channel.

**Acceptance Criteria:**

```gherkin
Given the template's base Event and AppEvent enums
When the event architecture is extended
Then AppEvent includes variants for: ScrcpyExited, AdbResponse(result), ConfigChanged, DeviceDetected(info), DeviceLost(serial), StateChanged(new_state), ErrorOccurred(message)
And background tokio tasks can send AppEvent variants through the event channel
And the main event loop dispatches each event to the appropriate handler
And the event handler supports both tick-based rendering and event-driven updates
```

**Technical Notes:**
- Template provides: Event::Tick, Event::Crossterm, Event::App(AppEvent)
- Extend AppEvent with domain variants
- Keep `mpsc::UnboundedChannel` (template pattern) — no backpressure for v1
- EventHandler::send() allows any code with a reference to emit events

---

### Story 1-4: state-machine

**Title:** Two-state machine with device-book and companion modes

**User Story:** As a developer, I want a state machine that transitions between device book mode and companion mode, so the UI correctly reflects what features are available based on scrcpy's lifecycle.

**Acceptance Criteria:**

```gherkin
Given the app starts in DeviceBook mode
When the user launches scrcpy successfully
Then the state transitions to Companion mode

Given the app is in Companion mode
When scrcpy exits (user closes it or process dies)
Then the state transitions back to DeviceBook mode
And all companion-mode UI is cleared/reset

Given the app is in DeviceBook mode
When the user attempts to access companion-only features
Then those features are visually disabled (dim) and non-functional

Given scrcpy launch fails
Then the state remains in DeviceBook mode
And an error is shown in the status bar
```

**Technical Notes:**
- Two states: DeviceBook, Companion
- Intermediate state not required for v1 (launch failure keeps in DeviceBook)
- FR-21: scrcpy-or-nothing — TUI only operates when scrcpy is running
- State transitions driven by scrcpy process lifecycle, not user action
- Device context (current serial) should be set on transition to Companion, cleared on transition back

---

### Story 1-5: split-layout

**Title:** Persistent split layout with sidebar panels and main area

**User Story:** As a user, I want a persistent split layout with a left sidebar and right main area, so all tools are always visible and one keypress away.

**Acceptance Criteria:**

```gherkin
Given the app is running at 80x24 or larger
Then the layout renders a left sidebar (1/3 width) and right main area (2/3 width)
And the sidebar contains stacked panels: Device Book, File Explorer, App Info
And the main area displays context-sensitive content based on active sidebar panel
And all panel borders use box-drawing characters

Given the terminal is resized
Then the layout recalculates proportionally
And no panels disappear unless height is below minimum

Given the terminal height is insufficient for all panels
Then App Info collapses first, then File Explorer
And Device Book is always visible
```

**Technical Notes:**
- FR-8: persistent split layout
- ratatui Constraint::Ratio(1,3) and Constraint::Ratio(2,3)
- Each panel: Constraint::Min(3) for collapse threshold
- UX spec: no padding inside panels, 1-char border

---

### Story 1-6: keyboard-navigation

**Title:** Keyboard navigation between and within panels

**User Story:** As a user, I want to navigate the TUI with vim-style keybindings, so I can move between and within panels without leaving the keyboard.

**Acceptance Criteria:**

```gherkin
Given the app is running with multiple sidebar panels
When the user presses j/k
Then selection moves within the active panel

When the user presses h/l
Then focus moves between sidebar and main area

When the user presses 1-4
Then focus jumps directly to the corresponding panel (1=Device Book, 2=File Explorer, 3=App Info, 4=Main Area)

When the user presses G
Then the cursor jumps to the bottom of the current list

When the user presses gg
Then the cursor jumps to the top of the current list
```

**Technical Notes:**
- FR-9: keyboard navigation
- Active panel visually distinguished (bold border, accent title)
- Inactive panels show dim content
- G/gg detection: need to handle the 'g' press + timeout or double-g

---

### Story 1-7: keybindings-config

**Title:** Configurable keybindings via config file

**User Story:** As a user, I want to customize keybindings via a hand-editable config file, so I can adapt the TUI to my workflow without recompiling.

**Acceptance Criteria:**

```gherkin
Given the default keybindings are active
When the app starts
Then all navigation and actions work with vim/lazygit defaults

Given a keybindings config file at ~/.config/scrcpy-tui/keybindings
When the app starts
Then keybindings are loaded from the file and override defaults

Given an invalid keybinding in the config file
When the app loads it
Then the invalid binding is skipped, a warning is shown, and defaults are used for that action

Given no keybindings config file exists
When the app starts
Then default keybindings are used and no error occurs
```

**Technical Notes:**
- FR-10: configurable keybindings
- Config file format: TOML (consistent with NFR-4)
- File location: `~/.config/scrcpy-tui/keybindings.toml`
- Each binding maps an action name to a key string
- Invalid bindings are skipped, not fatal

---

### Story 1-8: platform-abstraction

**Title:** Platform abstraction layer for signals, paths, and binary discovery

**User Story:** As a developer, I want a platform abstraction layer, so the codebase handles Windows/Linux/macOS differences in one module instead of scattered cfg attributes.

**Acceptance Criteria:**

```gherkin
Given the app runs on Windows
When it needs to find the adb binary
Then it checks PATH for adb.exe

Given the app runs on Linux/macOS
When it needs to find the adb binary
Then it checks PATH for adb

Given the app needs to signal scrcpy to close
When running on Windows, it uses Kill
When running on Unix, it uses SIGTERM

Given the app needs the config directory
When running on Windows, it uses APPDATA
When running on Linux, it uses XDG_CONFIG_HOME
When running on macOS, it uses ~/Library/Application Support
```

**Technical Notes:**
- NFR-6: platform support, Windows-first development
- Use `directories` crate for path resolution
- `cfg(target_os)` for signal differences
- Abstract: process signals, path handling, shell quoting, binary location

---

### Story 1-9: graceful-shutdown

**Title:** Graceful shutdown with panic hook and terminal restore

**User Story:** As a user, I want the TUI to shut down cleanly even on panic, so my terminal is never left in a broken state.

**Acceptance Criteria:**

```gherkin
Given the app is running
When the user presses q to quit
Then scrcpy is signaled to close (if running)
And the terminal state is restored (raw mode off, cursor visible, alternate screen exited)
And config is not half-written

Given the app panics during operation
When the panic hook fires
Then terminal state is restored before the panic message is displayed

Given scrcpy is running and the user quits
When the TUI exits
Then the scrcpy process is cleaned up (no zombie processes)
```

**Technical Notes:**
- NFR-2: crash safety
- Panic hook: `std::panic::set_hook` to call `ratatui::restore()`
- `ratatui::restore()` handles terminal cleanup
- Signal scrcpy on exit, then waitpid to reap
- Config writes are already atomic (Story 1-2)

---

## Epic 2: Device Book & Scrcpy Connection

Developer can open the app, see their saved devices, connect to one (or a new device), launch scrcpy, and have the TUI transition to companion mode. When scrcpy closes, the TUI returns to device book. USB devices show up automatically.

**FRs covered:** FR-1, FR-2, FR-3, FR-4, FR-5, FR-6, FR-7, FR-21, FR-22
**Also delivers:** Process management layer (scrcpy spawn/exit detection, adb command execution with timeout/cancellation), scrcpy adapter layer, pub/sub for state invalidation, ADB-as-unreliable-transport handling

### Story 2-1: process-management

**Title:** Process management layer for scrcpy lifecycle and adb commands

**User Story:** As a developer, I want a process management layer, so scrcpy lifecycle and adb commands are handled reliably with timeout and cancellation support.

**Acceptance Criteria:**

```gherkin
Given a scrcpy process is spawned
When it exits (user closes or crash)
Then the exit is detected within 1 second and an AppEvent::ScrcpyExited is dispatched

Given an adb command is executing
When the command takes longer than the configured timeout
Then the command is cancelled and an error result is returned

Given an adb command is executing
When the user cancels it
Then the child process is killed and the result indicates cancellation

Given the TUI is shutting down
When scrcpy is running
Then scrcpy is signaled to close before the TUI exits
```

**Technical Notes:**
- scrcpy: `tokio::process::Command` for spawn, `.wait()` in a tokio task for exit detection
- adb: `tokio::process::Command` with `tokio::time::timeout` wrapper
- Cancellation: `tokio::sync::CancellationToken` or `tokio::select!` with a cancel signal
- NFR-1: TUI must remain responsive — all process ops are async

---

### Story 2-2: scrcpy-adapter

**Title:** Scrcpy adapter layer for CLI flag construction and version isolation

**User Story:** As a developer, I want a scrcpy adapter module, so scrcpy CLI flag changes are contained in one place and don't leak throughout the codebase.

**Acceptance Criteria:**

```gherkin
Given a device entry with IP, port, and scrcpy flags
When the adapter constructs the scrcpy command
Then it produces a valid Command with the correct binary path, --tcpip flag, serial, and user flags

Given the scrcpy binary is not found
When the adapter attempts to build the command
Then it returns an error indicating the binary is missing

Given the platform abstraction provides the scrcpy binary path
When the adapter builds the command
Then it uses the platform-resolved path
```

**Technical Notes:**
- Contains all scrcpy CLI flag knowledge in one module
- Adapter constructs `tokio::process::Command` from a DeviceEntry
- Platform abstraction provides binary path
- FR-7 pre-launch checklist depends on this adapter

---

### Story 2-3: display-device-book

**Title:** Display device book in sidebar panel

**User Story:** As a user, I want to see my saved devices in the sidebar, so I can quickly select one to connect.

**Acceptance Criteria:**

```gherkin
Given the device book config contains 3 saved devices
When the app starts
Then the Device Book panel shows all 3 entries with alias and connection status indicator

Given a device is reachable via adb
Then its status indicator shows [OK]

Given a device is not reachable
Then its status indicator shows [!!]

Given the device book is empty
When the app starts
Then the Device Book panel shows "No devices. :connect <ip:port>"
```

**Technical Notes:**
- FR-1: display device book
- Device entries listed in config file order
- Status check: `adb -s <serial> get-state` on startup (passive, no auto-action)
- UX spec: DeviceEntry component with [OK]/[--]/[!!] indicators

---

### Story 2-4: usb-device-detection

**Title:** USB device auto-detection on startup

**User Story:** As a user, I want USB-attached devices to appear automatically in the device book, so I don't have to manually add devices connected by USB.

**Acceptance Criteria:**

```gherkin
Given a device is connected via USB
When the app starts
Then the device appears in the Device Book panel with model name and [OK] indicator

Given a USB device's serial matches a saved Device Entry
When the app displays the device list
Then the saved alias is shown instead of the model name

Given a USB device is disconnected after startup
When the next status check runs
Then the device's status changes to indicate it is no longer available
```

**Technical Notes:**
- FR-6: USB device auto-detection
- Run `adb devices` on startup, parse output
- Match USB serial against saved entries' serial field
- Status is passive indication only — no auto-action (FR-22)

---

### Story 2-5: connect-and-launch

**Title:** Connect to device and launch scrcpy from device book

**User Story:** As a user, I want to select a device from the device book and launch scrcpy, so I can start working with my device in one keypress.

**Acceptance Criteria:**

```gherkin
Given the user selects a device in the Device Book panel
When the user presses Enter
Then the pre-launch checklist runs (device reachable, scrcpy installed, ADB running)

Given all pre-launch checks pass
Then scrcpy launches with the device's saved flags
And the TUI transitions to companion mode
And the status bar shows "COMPANION | <alias> | Connected"

Given a pre-launch check fails
Then an error is shown in the status bar
And the TUI stays in device book mode

Given scrcpy exits while the TUI is in companion mode
Then the TUI transitions back to device book mode
And the status bar shows "Scrcpy closed"
And all companion data is cleared
```

**Technical Notes:**
- FR-2: connect and launch scrcpy
- FR-7: pre-launch checklist
- FR-21: scrcpy-or-nothing state transition
- Pre-launch checks: (1) device reachable via `adb -s <serial> get-state`, (2) scrcpy binary found, (3) adb server running
- scrcpy exit detection via process management layer (Story 2-1)

---

### Story 2-6: save-new-device

**Title:** Save new device to book after :connect

**User Story:** As a user, I want to save a newly connected device to the device book, so I don't have to type the IP address next time.

**Acceptance Criteria:**

```gherkin
Given the user types `:connect 192.168.1.100:5555` and the connection succeeds
Then the TUI shows a save prompt in the main area
And the alias field is pre-filled with the IP address
And the flags field is pre-filled with `--tcpip=192.168.1.100:5555`

Given the save prompt is shown
When the user edits the alias and presses Enter
Then the device is saved to the config file
And the device appears in the Device Book panel immediately

Given the save prompt is shown
When the user presses Esc
Then the device is not saved and the prompt closes
```

**Technical Notes:**
- FR-3: save new device to book
- Config write uses atomic writes (Story 1-2)
- Immediately visible in panel — no restart needed
- UX spec: Save Device mockup in main area

---

### Story 2-7: edit-device-entry

**Title:** Edit device book entry

**User Story:** As a user, I want to edit a device's alias, IP:port, and scrcpy flags, so I can keep the device book up to date without editing the config file manually.

**Acceptance Criteria:**

```gherkin
Given the user selects a device in the Device Book panel
When the user presses e
Then an edit form appears in the main area with current values pre-filled

Given the edit form is shown
When the user modifies a field and confirms
Then the config file is updated immediately
And the Device Book panel reflects the change immediately

Given the edit form is shown
When the user presses Esc
Then the edit is cancelled and no changes are made
```

**Technical Notes:**
- FR-4: edit device book entry
- Immediate persistence: write to config file on confirm
- UX: dev-time decision on edit form layout (inline vs main area form)

---

### Story 2-8: delete-device-entry

**Title:** Delete device book entry with confirmation

**User Story:** As a user, I want to remove a device from the device book with confirmation, so I don't accidentally delete entries.

**Acceptance Criteria:**

```gherkin
Given the user selects a device in the Device Book panel
When the user presses d
Then a confirmation prompt appears in the status bar: "Delete '<alias>'? [y/N]"

Given the confirmation prompt is shown
When the user presses y
Then the device is removed from the config file and the panel

Given the confirmation prompt is shown
When the user presses n or Esc
Then the deletion is cancelled
```

**Technical Notes:**
- FR-5: delete device book entry
- Confirmation required — no auto-delete
- UX spec: confirmation in status bar, not modal

---

## Epic 3: Device Tools

During a session, developer can browse both host and device filesystems, push/pull files, install APKs, and execute ad-hoc commands via `:` mode.

**FRs covered:** FR-15, FR-16, FR-17, FR-18, FR-19, FR-20
**Also delivers:** Dual filesystem abstraction (host + device via adb), transfer progress, shell execution with output capture and cancellation

### Story 3-1: host-filesystem-browser

**Title:** Browse host filesystem in main area

**User Story:** As a user, I want to browse my host PC's filesystem in the TUI, so I can find files to push to the device without leaving the TUI.

**Acceptance Criteria:**

```gherkin
Given the TUI is in companion mode and File Explorer is active
When the main area renders
Then the host filesystem browser shows the current directory listing with file sizes

Given the host browser is showing a directory listing
When the user presses j/k
Then the selection moves between entries

When the user presses l or Enter on a directory
Then the browser enters that directory

When the user presses h
Then the browser goes up one directory level

Given the host browser starts at the home directory
When the user first navigates to File Explorer
Then the starting directory is $HOME
```

**Technical Notes:**
- FR-16: browse host filesystem
- Directory listing via `std::fs::read_dir`
- Show: name, size (human-readable), type indicator (trailing / for directories)
- Navigation: j/k, l/Enter to enter, h to go up
- Starting dir: home directory (assumption from PRD)

---

### Story 3-2: device-filesystem-browser

**Title:** Browse device filesystem via adb

**User Story:** As a user, I want to browse the connected device's filesystem, so I can see what's on the device and find files to pull.

**Acceptance Criteria:**

```gherkin
Given the TUI is in companion mode and File Explorer is active
When the device browser renders
Then it shows the device filesystem starting from /sdcard/

Given the device browser is showing a directory listing
When the user navigates (j/k/l/h)
Then the navigation works identically to the host browser

Given an adb command to list a directory fails
When the browser tries to display it
Then an error message is shown in the status bar
And the browser stays in the parent directory
```

**Technical Notes:**
- FR-15: browse device filesystem
- Directory listing via `adb -s <serial> shell ls -la <path>`
- Parse ls output for: name, size, permissions
- Same navigation UX as host browser
- ADB as unreliable transport: timeout and error handling (NFR-1)

---

### Story 3-3: dual-panel-file-explorer

**Title:** Dual-panel file explorer with Tab switching and file operations

**User Story:** As a user, I want to switch between host and device panels in the file explorer, so I can see both filesystems simultaneously and perform operations between them.

**Acceptance Criteria:**

```gherkin
Given the File Explorer is active in companion mode
When the main area renders
Then it shows a dual-panel layout with host on the left and device on the right

When the user presses Tab
Then focus switches between host and device panels

Given the host panel has focus
Then it has a bold border and the device panel has a dim border

Given the device panel has focus
Then it has a bold border and the host panel has a dim border
```

**Technical Notes:**
- UX spec: FileExplorer component with dual-panel layout
- Tab key switches active panel
- Each panel independently scrollable and navigable
- Builds on Stories 3-1 and 3-2

---

### Story 3-4: push-pull-files

**Title:** Push and pull files with progress indicator

**User Story:** As a user, I want to push files to the device and pull files from the device, so I can transfer files without leaving the TUI.

**Acceptance Criteria:**

```gherkin
Given a file is selected on the host panel
When the user presses p
Then `adb push` executes and a progress gauge is shown in the main area
And the destination path defaults to the current device directory

Given a file is selected on the device panel
When the user presses P
Then `adb pull` executes and a progress gauge is shown in the main area
And the destination path defaults to the current host directory

Given a push or pull is in progress
When it completes successfully
Then the status bar shows "Pushed to <path>" or "Pulled to <path>"

Given a push or pull is in progress
When it fails
Then the status bar shows an error message

Given a push would overwrite an existing file
When the transfer starts
Then a confirmation prompt appears: "Overwrite <path>? [y/N]"
```

**Technical Notes:**
- FR-17: push and pull files
- Progress: ratatui Gauge widget, updated via progress events
- `adb push`/`adb pull` with `-s <serial>`
- Overwrite confirmation required (UX spec)
- NFR-1: TUI remains responsive during transfer (async process)

---

### Story 3-5: install-apk

**Title:** Install APK from host onto device

**User Story:** As a user, I want to install an APK from the host filesystem onto the device, so I can deploy builds without leaving the TUI.

**Acceptance Criteria:**

```gherkin
Given a .apk file is selected on the host panel
When the user presses i
Then `adb install -r <apk>` executes

Given the APK install completes successfully
Then the status bar shows "Installed successfully"

Given the APK install fails
Then the status bar shows "Install failed: <adb error message>"

Given a non-APK file is selected
When the user presses i
Then nothing happens (i binding only applies to .apk files)
```

**Technical Notes:**
- FR-18: install APK from host
- `adb install -r` for reinstall support
- Success/failure shown in TUI status bar
- Scrcpy window provides visual confirmation of installation on device

---

### Story 3-6: command-mode

**Title:** Command mode with : prompt for ad-hoc shell commands

**User Story:** As a user, I want to press : to enter a command mode, so I can execute any shell command against the connected device without leaving the TUI.

**Acceptance Criteria:**

```gherkin
Given the TUI is running
When the user presses :
Then a command bar appears at the bottom overlaying the status bar
And the cursor is in the command bar

Given the command bar is active
When the user types a command and presses Enter
Then the command executes via the host shell with ADB_SERIAL set
And output is displayed in the main area in a scrollable buffer

Given the command bar is active
When the user presses Esc
Then the command bar closes without executing

Given a long-running command is executing
When the user presses Ctrl+c or Esc
Then the command is cancelled

Given commands have been executed in the current session
When the user presses Up/Down arrows in command mode
Then previously executed commands are recalled (session-scoped history)
```

**Technical Notes:**
- FR-19: enter command mode
- FR-20: execute shell command
- Command bar overlays status bar (UX spec)
- `ADB_SERIAL` env var set for the command
- Session-scoped command history (not persisted)
- Cancellation via process management layer (Story 2-1)
- Scrollable output buffer: ratatui Paragraph with Scrollbar
