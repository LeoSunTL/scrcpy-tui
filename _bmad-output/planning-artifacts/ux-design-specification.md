---
stepsCompleted: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
inputDocuments:
  - planning-artifacts/prds/prd-adbt-2026-05-25/prd.md
  - planning-artifacts/architecture.md
  - planning-artifacts/epics.md
---

# UX Design Specification scrcpy-tui

**Author:** Leosu
**Date:** 2026-05-25

---

## Executive Summary

### Project Vision

scrcpy-tui is a keyboard-driven terminal UI companion for scrcpy (Android screen mirroring). It eliminates the need for developers to juggle multiple terminal windows by consolidating device connection management, file transfer, and ad-hoc command execution into a single TUI interface. The product is opinionated: it only works when scrcpy is running, supports a single device at a time, and never takes action automatically on behalf of the user. Pick a device from your device book, scrcpy launches with your saved flags, work with companion tools alongside the mirror, close when done.

### Target Users

**Primary persona:** Android app developer who daily-drives scrcpy to interact with a single device. Comfortable with terminal tools, vim keybindings, and config files. Currently juggles multiple terminal windows (scrcpy, adb shell) and wants to consolidate into one keyboard-driven interface.

**Non-users (v1):** QA teams managing device farms, CI/CD pipelines, non-technical users -- all explicitly out of scope.

### Key Design Challenges

1. **Two-mode state machine clarity:** The TUI has two distinct modes (device book mode before scrcpy starts, companion mode while scrcpy runs). Users must always know which mode they are in and what actions are available. The mode transition is binary and driven by an external process (scrcpy), not user action -- which means the UI must communicate state changes clearly without being jarring.

2. **Information density without overwhelm:** The persistent split layout packs device book, file explorer, and app info panels alongside a main content area, all within terminal constraints. Achieving lazygit-level density while remaining scannable requires careful visual hierarchy using only terminal styling (bold, reversed, dim, underline -- no color reliance).

3. **Terminal-native keyboard interaction:** Every action must be keyboard-driven with vim conventions. Navigation between and within panels, command mode entry, filtering, and file operations all compete for keybindings. The design must feel natural to vim/lazygit users without requiring memorization.

### Design Opportunities

1. **One-flow device connection:** The device book is the front door. If selecting a device and launching scrcpy feels as natural as opening a file in vim, the entire product feels effortless. This is the moment where users realize "this is better."

2. **Always-visible companion tools:** Unlike juggling terminals, every tool is always one keypress away. The persistent layout means no context switching, no window management, no re-typing device serials. This is the core value proposition and the experience to nail.

3. **Terminal-native elegance:** Terminal UIs can feel either dated or refined. By respecting the user's terminal theme, using box-drawing characters for clean panel borders, and employing style (not color) for hierarchy, the product can feel polished without fighting the user's environment.

## Core User Experience

### Defining Experience

The defining experience of scrcpy-tui is the **select-and-connect flow**: pick a saved device from the device book, press Enter, and scrcpy launches with all your saved flags while the TUI transitions seamlessly into companion mode with all tools immediately available. This is the interaction that, if nailed, makes everything else follow. It replaces the multi-step ritual of opening terminals, typing IP addresses, remembering scrcpy flags, and managing windows with a single keypress.

### Platform Strategy

**Platform:** Terminal (CLI TUI). Not web, not mobile, not desktop GUI.

**Runtime constraints:**
- crossterm for terminal I/O (raw mode, alternate screen buffer)
- ratatui for synchronous rendering (immediate-mode: rebuild entire frame each tick)
- Terminal must support at least 256-color; truecolor preferred but not required
- No mouse dependency; mouse support is optional enhancement only
- No touch interaction; keyboard is the sole input method

**Platform-specific considerations:**
- Developed on Windows first (ConPTY, path separators, process spawning differences)
- Terminal resize events must trigger layout recalculation (crossterm provides these)
- Scrcpy runs as a separate GUI window -- the TUI never embeds it
- ADB binary location varies by OS (path abstraction needed)

**Offline behavior:** Not applicable. The TUI requires both ADB connectivity and scrcpy to function. There is no offline mode -- the product's purpose is device interaction.

### Effortless Interactions

1. **Device selection and launch:** Navigate device book with j/k, press Enter to connect. Zero typing required for known devices. The saved flags handle all scrcpy configuration automatically.

2. **Panel switching:** Press h/l to move between sidebar and main area. Press 1-5 to jump directly to a specific panel. No nested menus, no modal dialogs for navigation.

3. **Command mode:** Press : to open the command bar at bottom, type any adb command, press Enter. Output appears in main area. Esc cancels. This is the escape hatch -- everything else has a dedicated panel, but command mode ensures nothing is impossible.

### Critical Success Moments

1. **First connection:** User selects a device from the device book and scrcpy launches. If this feels instant and error-free, the user trusts the tool. If scrcpy fails to launch or the pre-launch checklist surfaces a confusing error, trust is lost immediately.

2. **Scrcpy-death recovery:** When scrcpy exits (user closes it, device disconnects), the TUI must transition back to device book mode cleanly. No stale data, no frozen panels, no confusing state. The user sees the device book again and can reconnect. This moment determines whether the tool feels reliable or fragile.

### Experience Principles

1. **Keyboard-first, always.** Every action is accessible via keyboard. Vim conventions are the default. Mouse is an optional enhancement, never a requirement. If an interaction cannot be expressed as a keybinding, it does not belong in the product.

2. **Persistent visibility.** All tools are always visible. No screen switching, no hidden panels, no drill-down navigation. The split layout ensures the user never loses context. What you need is always one keypress away.

3. **Terminal-native respect.** The UI works within the user's terminal theme. No hard-coded colors that clash with light/dark themes. Visual hierarchy through style (bold, reversed, dim), not color. Box-drawing characters for structure, not ASCII art approximations.

4. **Explicit over automatic.** The system never acts on its own. No auto-reconnect, no auto-save, no auto-filter. The user is always the operator. Status changes are displayed, not acted upon. This is a product principle, not just a UX principle.

## Desired Emotional Response

### Primary Emotional Goals

**Efficient and in control.** The user should feel like a power user who has consolidated their workflow into a single, responsive interface. The emotional payoff is the elimination of juggling -- instead of three terminals and a mental model of which window has which device, everything is in one place, responding instantly to every keystroke.

### Emotional Journey Mapping

**First launch (Discovery):** Curious but skeptical. "Can a TUI really replace my terminal workflow?" The device book panel must immediately feel familiar -- it is a list, like a file browser, like a vim buffer list. The user should feel recognition, not confusion.

**First connection (Core experience):** Relief and mild delight. "That was one keypress instead of five commands." The scrcpy window opens alongside the TUI, and the transition to companion mode is smooth. The user feels productive immediately.

**During session (Sustained use):** Focused and calm. The user is working with the device via scrcpy and glancing at the TUI for logs, file operations, and commands. The TUI should feel like a quiet, reliable assistant -- always there, never in the way. No flashing, no auto-scrolling that steals attention, no pop-ups.

**Error state (Recovery):** Informed, not anxious. When scrcpy dies or an adb command fails, the error is shown clearly in the status bar. The TUI does not crash, does not freeze, does not show a stack trace. The user sees what happened and what they can do about it.

**Return visit (Retention):** Comfortable familiarity. "My devices are there, my keybindings are there, I just press Enter and go." The tool should feel like a well-worn keyboard shortcut -- invisible until needed, then instantly responsive.

### Micro-Emotions

**Confidence vs. Confusion:** Confidence comes from clear mode indication (device book vs. companion), consistent keybindings, and immediate visual feedback on every action. Confusion arises from ambiguous states -- e.g., is the device connected or disconnected? Every state must have a clear visual indicator.

**Trust vs. Skepticism:** Trust is built by the pre-launch checklist (verifying scrcpy and ADB before attempting launch) and by never showing stale data (file explorer refreshes on navigation). Skepticism arises from silent failures or delayed feedback.

**Accomplishment vs. Frustration:** Accomplishment comes from the one-keypress workflows -- Enter to connect, : to run a command. Frustration comes from multi-step confirmations for simple tasks or unclear error messages when things go wrong.

### Design Implications

- **Efficient/in-control** --> Persistent split layout, always-visible panels, zero-screen-switching navigation, vim keybindings as defaults
- **Confident/trusting** --> Clear mode indicator in status bar, pre-launch checklist, immediate feedback on all actions, no stale data
- **Calm/focused** --> No auto-scroll stealing focus, no pop-up modals, no animations, no auto-actions. The TUI is passive until the user acts.

### Emotional Design Principles

1. **Quiet competence.** The TUI does its job without fanfare. Success is a smooth transition, not a congratulatory message. Failure is a clear error, not a crash.

2. **Predictable responsiveness.** Every keypress produces an immediate visual change. If a command takes time, a spinner or progress indicator appears within 200ms. The user never wonders "did that work?"

3. **No surprises.** The system never takes action the user did not initiate. No auto-reconnect, no auto-save, no auto-filter. What the user sees is what they asked for.

## UX Pattern Analysis and Inspiration

### Inspiring Products Analysis

**lazygit:**
- Core problem solved: Git operations without memorizing CLI flags or juggling git command output
- Navigation: Split-panel layout with sidebar sections (Status, Files, Branches, Commits, Stash) and main content area. h/l switches between panels, j/k navigates within. This is the direct inspiration for scrcpy-tui's layout.
- Key insight: Persistent visibility of all context eliminates the need for mental model management. The user never has to remember "which screen am I on?" because everything is visible.
- Transferable: Split-panel architecture, panel-stack sidebar, number-key jumps (1-5), command bar at bottom for ad-hoc operations.

**vim:**
- Core problem solved: Text editing without leaving the keyboard home row
- Navigation: Modal editing (normal/insert/visual/command-line modes). Commands are composable and discoverable through convention (d+w = delete word, y+y = yank line).
- Key insight: Modal behavior is powerful when mode is clearly indicated and transitions are fast. The cost of modes is confusion; the solution is persistent mode indication.
- Transferable: : command mode, / search/filter mode, G/gg for scroll anchors, h/j/k/l navigation, Esc as universal cancel.

**htop:**
- Core problem solved: System monitoring without switching to a separate tool
- Navigation: Function-key shortcuts displayed in a legend bar at the bottom. All information is visible simultaneously. Tree view, sort, filter are all one-keypress operations.
- Key insight: For monitoring tools, the information density is the value. Every pixel of terminal space should show useful data.
- Transferable: Status information always visible, function-key legends, dense information display, single-key filters.

### Transferable UX Patterns

**Navigation Patterns:**
- Split-panel with sidebar stack (lazygit) --> scrcpy-tui's primary layout pattern
- Number-key panel jumps (lazygit) --> 1-4 to jump to Device Book, File Explorer, App Info, Main Area
- h/l cross-panel navigation (lazygit) --> Move focus between sidebar and main area

**Interaction Patterns:**
- : command mode (vim) --> Ad-hoc ADB command execution
- G/gg scroll anchors (vim) --> Jump to bottom/top of file list

**Visual Patterns:**
- Bold/reversed for active items (lazygit) --> Active panel, selected device, current log line
- Dim for inactive content (lazygit) --> Inactive panels, disabled actions in device book mode
- Box-drawing panel borders (lazygit) --> Clean visual separation between panels

### Anti-Patterns to Avoid

1. **Full-screen switches:** Never replace the entire screen with a different view. The persistent layout is the product. If a feature requires a full-screen view, redesign the feature to fit the layout.
2. **Modal dialogs for routine operations:** Confirmation dialogs for destructive operations (delete device) are acceptable. Confirmation for routine operations (connect, save) is not.
3. **Color-dependent information:** Never convey meaning through color alone. A red status indicator must also have a text label or symbol. Users may have color-blindness, custom terminal themes, or monochrome terminals.
5. **Mouse-required interactions:** Every action must be achievable via keyboard. Mouse support is an optional enhancement, never a dependency.

### Design Inspiration Strategy

**What to Adopt:**
- Lazygit's split-panel sidebar layout -- because it directly maps to scrcpy-tui's persistent visibility requirement
- Vim's command mode pattern (`:` prefix) -- because the target users already know it and it provides the escape hatch for any adb command
- Vim's filter/search pattern (`/` prefix) -- because it provides immediate, lightweight filtering without a separate screen

**What to Adapt:**
- Lazygit's panel stack -- adapt from git-specific panels (Status, Files, Branches) to device-specific panels (Device Book, File Explorer, App Info)
- htop's function-key legend -- adapt from function keys to single-letter keys (vim convention) and display only context-relevant shortcuts
- Vim's modal editing -- adapt from text editing modes to TUI modes (normal navigation, filter mode, command mode)

**What to Avoid:**
- GUI-style dropdown menus or context menus -- do not fit terminal paradigm
- Tab-based navigation (like terminal tabs) -- conflicts with persistent visibility principle
- Wizard/stepper flows -- contradicts the direct, one-keypress ethos
- Loading spinners that block interaction -- the TUI must remain responsive during all operations

## Design System Foundation

### Design System Choice

**Custom design system for TUI.** scrcpy-tui uses a custom, terminal-native design system built on ratatui's `Style` and `Text` types. There is no off-the-shelf TUI design system comparable to Material Design or Ant Design for web. The design system is expressed as a Rust module containing style constants, color definitions, and reusable widget builders.

### Rationale for Selection

1. **No viable alternatives exist.** Terminal UI design systems are not a mature category. ratatui provides widget primitives (Paragraph, List, Table, Block, Gauge) but no opinionated design system layer. Building custom is not a choice -- it is the only option.

2. **Terminal constraints require custom thinking.** The design system must handle terminal-specific concerns: character-cell alignment, box-drawing character sets, crossterm style attributes (bold, dim, italic, underline, reversed, slow_blink), and terminal theme detection. No web-oriented design system addresses these.

3. **Minimal scope makes custom feasible.** The product has approximately 10 distinct UI components. A custom system for this scope is manageable and produces better results than forcing a web paradigm into a terminal.

### Implementation Approach

**Style module structure** (`src/ui/styles.rs`):
- `Theme` struct holding all style definitions, constructed from terminal color detection
- `Styles` constants for each component state (active panel, inactive panel, selected item, status bar, command bar, etc.)
- `Palette` enum for terminal theme awareness (Dark, Light, NoColor)

**Widget builders** (`src/ui/widgets/`):
- `SidebarPanel` -- renders a titled, bordered panel with optional focus indicator
- `DeviceList` -- renders device entries with status indicators
- `FileExplorer` -- renders directory listing with file metadata
- `CommandBar` -- renders the `:` command input at bottom
- `StatusBar` -- renders mode, device info, and keybinding hints

**Design tokens** (expressed as Rust constants):
- Panel border: unicode box-drawing characters (single-line)
- Focus indicator: bold + reversed on panel title
- Selected item: reversed foreground/background
- Inactive content: dim modifier
- Status indicators: text symbols, not color alone (e.g., [OK], [--], [!!])

### Customization Strategy

**Terminal theme awareness:**
- On startup, detect terminal color support via crossterm
- If terminal supports truecolor/256-color, use a themed palette that respects common dark/light conventions
- If terminal is monochrome or NoColor mode is detected, fall back to style-only hierarchy (bold, reversed, dim, underline)
- All visual distinction must work in style-only mode; color is always enhancement, never requirement

**User customization:**
- Color overrides are not supported in v1 (deferred to v2)
- Keybindings are configurable via `~/.config/scrcpy-tui/keybindings` (plain text, hand-editable)

## 2. Core User Experience

### 2.1 Defining Experience

The defining experience is **select-device-and-launch**: the user navigates the device book with j/k, presses Enter on a saved device, and scrcpy launches with all pre-configured flags while the TUI transitions to companion mode. This one interaction replaces the entire multi-terminal setup ritual.

**User's description to a friend:** "I just press Enter on my device name and scrcpy opens with all my flags. Logs are right there, file browser is right there. One window."

### 2.2 User Mental Model

**Current workflow (the problem):**
1. Open terminal 1, type `adb connect 192.168.1.50:5555`
2. Open terminal 2, type `scrcpy --no-audio --max-size 720 --tcpip=192.168.1.50:5555 --kill-adb-on-close`
3. Open terminal 3, type `adb -s <serial> shell` for device commands
4. Switch between terminals to push files, run commands
5. When done, close each terminal manually

**Expected workflow (the solution):**
1. Open scrcpy-tui. Device book shows "Pixel 8 desk".
2. Press j to select, Enter to connect.
3. Scrcpy launches. TUI shows file explorer, command mode.
4. Work. When done, close scrcpy. TUI returns to device book.

**Mental model mapping:** The user thinks in terms of "my devices" and "what I want to do with my device." The TUI mirrors this: the device book is the starting point, and all tools are organized around the connected device.

### 2.3 Success Criteria

1. **Connection in under 2 seconds:** From pressing Enter to seeing scrcpy window open and TUI in companion mode. Pre-launch checklist runs in parallel, not sequentially.
2. **Zero memorization for core flows:** Navigate with j/k/h/l, select with Enter, cancel with Esc. These are vim conventions the user already knows.
3. **Immediate visual feedback on every action:** Pressing any key produces a visible change within one render frame (16ms at 60fps terminal). Long-running operations show a spinner within 200ms.
4. **Clean scrcpy-death recovery:** When scrcpy exits, the TUI transitions to device book mode within 500ms with no stale data, no frozen panels, no error modals.

### 2.4 Novel UX Patterns

**Established patterns (adopt directly):**
- Split-panel sidebar layout (lazygit)
- Vim navigation conventions (h/j/k/l, G, gg, /, :)
- Number-key panel jumps (lazygit)
- Command bar at bottom (vim, lazygit)

**Adapted patterns:**
- Two-mode state machine (device book vs. companion): Adapted from vim's modal editing concept, but the mode transition is triggered externally (scrcpy process lifecycle) rather than by user keypress. The mode indicator must be more prominent than vim's because the user did not initiate the transition.

**No novel interaction patterns required.** The product's value comes from consolidation, not invention. Every interaction pattern has a proven precedent in lazygit, vim, or htop.

### 2.5 Experience Mechanics

**Core Flow: Select and Connect**

1. **Initiation:** TUI opens in device book mode. Sidebar shows Device Book panel with focus. Main area shows welcome/empty state. Cursor is on the first device entry (or the empty-state message if no devices saved).

2. **Interaction:** User presses j/k to navigate device list. Each entry shows alias and connection status. User presses Enter on desired device.

3. **Feedback:** Pre-launch checklist runs (device reachable, scrcpy installed, ADB running). Checklist results shown briefly in status bar. If pass: scrcpy spawns, TUI transitions to companion mode (sidebar switches focus to File Explorer panel, main area shows file browser). If fail: error message in status bar, no mode transition.

4. **Completion:** Scrcpy window opens alongside TUI. User is in companion mode. All panels are active.

## Visual Design Foundation

### Color System

**Principle: Color is enhancement, never requirement.** All information must be conveyable through style attributes alone (bold, reversed, dim, underline). Color adds visual polish but must not be the sole carrier of meaning.

**Palette approach: Terminal-theme-aware.** The TUI detects the terminal's color capabilities and selects an appropriate palette.

```
Dark theme (default for dark terminal backgrounds):
  - Foreground:     terminal default
  - Background:     terminal default
  - Accent:         Cyan (ANSI 6)       -- active panel title, mode indicator
  - Success:        Green (ANSI 2)      -- connected status, OK results
  - Warning:        Yellow (ANSI 3)     -- pending operations, caution
  - Error:          Red (ANSI 1)        -- disconnected status, error results
  - Muted:          DarkGray (ANSI 8)   -- inactive content, panel borders
  - Highlight:      White (ANSI 7)      -- selected items (with reversed)

Light theme (for light terminal backgrounds):
  - Same semantic mapping, but the TUI uses the terminal's default fg/bg
  - Accent colors adjusted for contrast on light backgrounds
  - No hard-coded dark/light detection in v1 -- user can override via config in v2

NoColor theme (monochrome terminals or user preference):
  - All visual distinction through style only
  - Bold for active/selected items
  - Dim for inactive/muted content
  - Reversed for focus indicators
  - Underline for interactive elements
```

**Semantic color mappings:**
- Device status connected: Green + bold alias text
- Device status available: Default + normal alias text
- Device status unreachable: Red alias text (or dim + "[!!]" suffix in NoColor)
- Active panel: Bold + cyan title bar (or bold + reversed in NoColor)
- Inactive panel: Dim title bar, dim border

### Typography System

**Terminal typography is constrained to the user's terminal font.** The TUI does not control font face or size. The design system works within these constraints:

**Character set choices:**
- Panel borders: Unicode box-drawing characters (U+2500 single horizontal, U+2502 single vertical, U+250C top-left corner, etc.)
- Status indicators: ASCII text symbols `[OK]`, `[--]`, `[!!]` (not emoji, not unicode symbols)
- Tree indicators: Unicode box-drawing for file explorer tree (`|`, `+--`, `` `-- `)
- Scrollbar: Unicode block characters (U+2588 full block, U+2591 light shade) for scroll indicator

**Text hierarchy (via ratatui Style):**
- **Panel title:** Bold + accent color (or bold + reversed in NoColor)
- **Selected item:** Reversed (swapped fg/bg)
- **Normal content:** Default terminal fg/bg
- **Dim content:** Dim modifier (for inactive panels, timestamps, file metadata)
- **Emphasis:** Bold (for current device name in status bar, active filter text)
- **Interactive hint:** Underline (for keybinding hints in status bar)

**Content density:**
- Single character-cell precision for layout (no sub-character positioning)
- One-row-per-item in lists (device entries, file entries)
- Panel titles occupy one row
- Status bar occupies one row at bottom
- Command bar occupies one row at bottom (overlays status bar when active)

### Spacing and Layout Foundation

**Layout structure:** Persistent split layout with fixed proportions.

```
+------------------------------ terminal width ----------------------------+
|                                                                          |
| +---- sidebar (1/3) ----+ +--------- main area (2/3) --------------+    |
| |                        | |                                           |    |
| | [Device Book]        | |                                           |    |
| |  > Pixel 8 desk      | |                                           |    |
| |    Galaxy S24 lab     | |                                           |    |
| |    USB: Pixel 6      | |        (context-sensitive content)        |    |
| |                        | |                                           |    |
| | [File Explorer]      | |                                           |    |
| |  > /home/user/       | |                                           |    |
| |                        | |                                           |    |
| | [App Info]           | |                                           |    |
| |  > com.example.app   | |                                           |    |
| |                        | |                                           |    |
| +------------------------+ +-------------------------------------------+    |
| [DEVICE BOOK | Pixel 8 desk | Connected]     [q:quit j/k:nav Enter:go]  |
+-------------------------------------------------------------------------+
```

**Layout constraints (ratatui):**
- Sidebar: `Constraint::Ratio(1, 3)` of terminal width
- Main area: `Constraint::Ratio(2, 3)` of terminal width
- Sidebar panels: Proportional height allocation with `Constraint::Min(3)` per panel
- Each panel gets at least 3 rows (title + 2 content rows) before panels start collapsing
- If terminal height is insufficient for all panels, panels collapse in priority order (App Info first, then File Explorer)

**Spacing rules:**
- 0 padding inside panels (maximum content density)
- 1-character border around each panel (box-drawing characters)
- Panel titles: 1 space after border, text, then filled to border with spaces
- No vertical padding between sidebar panels (borders serve as visual separation)
- 1 space padding between sidebar and main area (the border characters create this naturally)

### Accessibility Considerations

**Terminal accessibility is inherently limited.** Screen readers cannot interpret TUI layouts in the same way they interpret web or native GUI applications. The design system compensates where possible:

1. **Style-only mode (NoColor):** All information conveyable without color. This serves users with color blindness and users with monochrome terminals.
2. **Clear text labels:** Status indicators use text (`[OK]`, `[--]`, `[!!]`) not color alone. Log levels use single-letter prefixes (V, D, I, W, E, F) visible in NoColor mode.
3. **Keyboard-only operation:** No mouse required. All navigation and actions via keyboard. This is a core principle, not just an accessibility feature.
4. **Focus indicators:** Active panel always has a visually distinct title (bold + accent color, or bold + reversed in NoColor). The user always knows where they are.
5. **No time-based interactions:** No hover states, no auto-dismissing notifications, no timed interactions. All state changes persist until the user acts.

## Design Direction Decision

### Design Directions Explored

**Direction A: Dense Information (lazygit-clone approach)**
- Maximum content density, minimal whitespace
- All sidebar panels always expanded
- Box-drawing borders only, no extra decorations
- Status bar with all keybindings visible

**Direction B: Focused Context (htop-inspired approach)**
- Active sidebar panel expands, others collapse to title-only
- More main area real estate for focused content
- Function-key legend bar at bottom
- Denser status information in header

**Direction C: Balanced View (chosen)**
- Sidebar panels all visible but scrollable (not collapsed)
- Active panel gets visual focus (bold border, accent title)
- Inactive panels show first 2-3 items as preview
- Command bar overlays status bar only when active
- Context-sensitive keybinding hints in status bar

### Chosen Direction

**Direction C: Balanced View.** This direction combines the persistent visibility of Direction A with the contextual focus of Direction B. All panels are always visible (supporting the "persistent visibility" principle), but the active panel is clearly distinguished, and the main area dedicates its full space to the active panel's content.

### Design Rationale

1. **Persistent visibility is the product's value.** Direction A gets this right but sacrifices focus. Direction B sacrifices visibility for focus. Direction C keeps everything visible while making the active context unmistakable.

2. **Preview items in inactive panels reduce navigation.** Showing the first 2-3 items in each inactive panel gives the user at-a-glance awareness without requiring panel switches. This is the lazygit pattern and it works.

3. **Command bar overlay (not persistent) saves vertical space.** The command bar only appears when the user presses `:`. This reclaims the bottom row for the status bar during normal operation.

4. **Context-sensitive keybinding hints reduce cognitive load.** The status bar shows only the keybindings relevant to the current mode and panel, not all keybindings. This keeps the hint useful without being overwhelming.

### Implementation Approach

**ratatui layout implementation:**
- Root: `Layout::vertical([Constraint::Min(3), Constraint::Length(1)])` -- main area + status bar
- Main area: `Layout::horizontal([Constraint::Ratio(1, 3), Constraint::Ratio(2, 3)])` -- sidebar + content
- Sidebar: `Layout::vertical(vec![...panel_heights...])` -- stacked panels
- Each panel: `Block::bordered().title(panel_title).border_style(border_style)`
- Active panel: `border_style = Style::default().add_modifier(BOLD).fg(CYAN)`
- Inactive panel: `border_style = Style::default().add_modifier(DIM)`

## User Journey Flows

### UJ-1: Returning User Connects to Known Device

```
[App Opens]
    |
    v
[Device Book Mode]
    |-- Sidebar: Device Book panel active
    |-- Main: Empty/welcome state
    |
    v
[User presses j/k to navigate device list]
    |-- Highlight moves between entries
    |-- Main area shows selected device details (alias, IP, flags)
    |
    v
[User presses Enter on "Pixel 8 desk"]
    |
    v
[Pre-launch checklist runs]
    |-- Status bar shows: "Checking device..."
    |-- Pass: proceed
    |-- Fail: show error in status bar, return to device list
    |
    v
[Scrcpy spawns with saved flags]
    |-- Status bar shows: "Launching scrcpy..."
    |-- scrcpy window opens on user's display
    |
    v
[Companion Mode Active]
    |-- Mode indicator: "COMPANION | Pixel 8 desk"
    |-- Sidebar: File Explorer panel becomes active
    |-- Main area: File browser begins
    |-- All companion panels enabled
    |
    v
[User works with device via scrcpy + TUI tools]
    |
    v
[User closes scrcpy window]
    |
    v
[Device Book Mode]
    |-- Mode indicator: "DEVICE BOOK"
    |-- Sidebar: Device Book panel active
    |-- All companion panels disabled (dim, no content)
    |-- Status bar: "Scrcpy closed"
```

### UJ-2: New User Connects to New Device

```
[App Opens]
    |
    v
[Device Book Mode - Empty]
    |-- Sidebar: Device Book panel shows "No devices. :connect <ip:port>"
    |-- Main area: Welcome message with instructions
    |
    v
[User presses : to enter command mode]
    |-- Command bar appears at bottom: ":"
    |-- Cursor in command bar
    |
    v
[User types "connect 192.168.1.100:5555"]
    |
    v
[User presses Enter]
    |-- adb connect executes
    |-- Status bar: "Connecting to 192.168.1.100:5555..."
    |
    +-- Success: proceed
    +-- Fail: show error in command output, return to command mode
    |
    v
[Save prompt in main area]
    |-- "Save device to book?"
    |-- Alias field: editable, pre-filled with "192.168.1.100"
    |-- Scrcpy flags field: editable, pre-filled with "--tcpip=192.168.1.100:5555"
    |-- [Enter] to save, [Esc] to skip
    |
    v
[User types "Galaxy S24 lab" and presses Enter]
    |-- Device saved to config file
    |-- Device appears in Device Book panel
    |
    v
[Pre-launch checklist + scrcpy spawn]
    |-- (same as UJ-1)
```

### UJ-3: Developer Pushes a File to Device

```
[Companion Mode Active]
    |
    v
[User presses 2 to jump to File Explorer panel]
    |-- Sidebar: File Explorer panel active
    |-- Main area: Two-panel file browser (host | device)
    |
    v
[User navigates host filesystem to find file]
    |-- j/k: move selection
    |-- l/Enter: enter directory
    |-- h: go up one directory
    |
    v
[User selects target file]
    |-- Main area shows file details (size, date)
    |
    v
[User presses p to push file to device]
    |-- Status bar: "Pushing file..."
    |-- Progress gauge shown in main area
    |
    v
[Push completes]
    |-- Status bar: "Pushed to /sdcard/Download/filename"
    |-- File appears in device panel
```

### UJ-4: Developer Installs APK

```
[Companion Mode Active]
    |
    v
[User presses 2 to jump to File Explorer panel]
    |-- Sidebar: File Explorer panel active
    |-- Main area: Two-panel file browser (host | device)
    |-- Default host directory: $HOME
    |
    v
[User navigates host filesystem to APK directory]
    |-- j/k: move selection
    |-- l/Enter: enter directory
    |-- h: go up one directory
    |
    v
[User selects "app-debug.apk"]
    |-- Main area shows file details (size, date)
    |
    v
[User presses i to install]
    |-- Status bar: "Installing app-debug.apk..."
    |-- adb install executes
    |
    +-- Success: Status bar: "Installed successfully"
    +-- Fail: Status bar: "Install failed: [adb error message]"
    |
    v
[User verifies in scrcpy window]
```

### Journey Patterns

**Navigation pattern (universal):**
- j/k: navigate within current panel
- h/l: navigate between sidebar and main area (or host/device in file explorer)
- 1-5: jump directly to panel
- Enter: activate/confirm
- Esc: cancel/back

**Filter/search pattern (command mode):**
- / or :: enter input mode
- Type query
- Enter: execute
- Esc: cancel

**State transition pattern:**
- Device Book mode: limited panels active, command mode available for :connect
- Companion mode: all panels active, scrcpy running
- Transition triggered by scrcpy lifecycle, not user keypress

### Flow Optimization Principles

1. **Minimize steps to value:** The most common action (connect to known device) is two keypresses (j/k + Enter). No confirmations, no menus.
2. **Progressive disclosure:** The status bar shows only context-relevant keybindings. The command bar appears only when invoked. Filters appear only when / is pressed.
3. **Fail fast and clearly:** Pre-launch checklist catches problems before scrcpy spawn. ADB command failures show immediately in the status bar. No silent failures.
4. **Preserve user context:** Navigating away from a panel and back preserves scroll position and state.

## Component Strategy

### Design System Components (ratatui built-ins)

The following ratatui widgets serve as foundation components:
- `Block` -- bordered container with title (used for all panels)
- `Paragraph` -- multi-line text display (used for command output, welcome text)
- `List` -- selectable item list (used for device book, file explorer)
- `Table` -- structured rows with columns (used for file details, app info)
- `Gauge` -- progress bar (used for file transfer progress)
- `Layout` -- spatial arrangement (used for split layout, panel stacking)
- `Scrollbar` -- scroll position indicator (used for file lists)

### Custom Components

#### SidebarPanel

**Purpose:** Renders a titled, bordered panel in the sidebar stack with visual focus indication.

**Anatomy:**
```
+--- Device Book --------+   <-- active: bold border + accent title
| > Pixel 8 desk   [OK] |   <-- selected item: reversed
|   Galaxy S24 lab [--]  |   <-- normal item
|   USB: Pixel 6   [OK] |   <-- USB device
+------------------------+

+--- File Explorer ------+   <-- inactive: dim border + dim title
|   /home/user/          |   <-- preview content (dim)
|   ...                  |   <-- collapsed indicator
+------------------------+
```

**States:**
- Active: Bold border, accent-colored title, normal content
- Inactive: Dim border, dim title, dim preview content (2-3 items max)
- Empty: Normal border, title + "No items" message

**Keybindings:** Number keys 1-4 jump to specific panels; h/l moves focus between panels.

#### DeviceEntry

**Purpose:** Renders a single device in the device book list with alias and connection status.

**Anatomy:**
```
  > Pixel 8 desk       [OK]   <-- selected, connected
    Galaxy S24 lab     [--]   <-- normal, available (not connected)
    USB: Pixel 6      [OK]   <-- USB device, connected
    Broken Device     [!!]   <-- unreachable
```

**States:**
- Selected + Connected: Reversed text, `[OK]` in green
- Selected + Available: Reversed text, `[--]` in default
- Selected + Unreachable: Reversed text, `[!!]` in red
- Normal + Connected: Normal text, `[OK]` in green
- Normal + Available: Normal text, `[--]` in default
- Normal + Unreachable: Dim text, `[!!]` in red

**Interaction:** Enter to connect (device book mode only), e to edit, d to delete (with confirmation).

#### FileExplorer

**Purpose:** Renders a dual-panel (host | device) filesystem browser.

**Anatomy:**
```
+--- Host ---------------+ +--- Device --------------+
| > /home/user/projects/ | | > /sdcard/Download/     |
|   ..                   | |   ..                    |
|   app-debug.apk  2.3M  | |   backup.tar   15.2M   |
|   app-release.apk 1.8M | |   photo.jpg     3.1M   |
|   build/               | |   logs/                 |
+-------------------------+ +-------------------------+
```

**States:**
- Host side active: Host panel bold border, device panel dim
- Device side active: Device panel bold border, host panel dim
- Directory: Trailing `/`, Enter/l to enter
- File: Size shown, Enter to open/action
- APK file: Size shown, `i` to install

**Keybindings:** j/k navigate, h go up, l/Enter enter directory, Tab switch host/device, i install APK, p push file, P pull file.

#### CommandBar

**Purpose:** Renders the `:` command input line at the bottom of the TUI, overlaying the status bar.

**Anatomy:**
```
:connect 192.168.1.100:5555_                    <-- cursor shown
```

**States:**
- Hidden: Not rendered; status bar occupies full bottom row
- Active: Renders over status bar; `:` prefix shown; cursor after prefix
- Executing: Input frozen; spinner or "Running..." indicator
- Output: Command output displayed in main area

**Keybindings:** Enter to execute, Esc to cancel, Backspace to delete, Up/Down for command history.

#### StatusBar

**Purpose:** Renders mode, device info, and context-sensitive keybinding hints at the bottom of the TUI.

**Anatomy:**
```
DEVICE BOOK | 3 devices | USB: Pixel 6        j/k:nav  Enter:connect  e:edit  ::cmd  q:quit
COMPANION | Pixel 8 desk | Connected            j/k:nav  /:filter  s:save  ::cmd  q:quit
```

**States:**
- Device Book mode: Shows "DEVICE BOOK", device count, USB detection status
- Companion mode: Shows "COMPANION", device alias, connection status
- Command executing: Briefly shows "Running..." or spinner
- Error: Shows error message for 3 seconds, then returns to normal

**Content rules:**
- Mode indicator is always the first element, separated by `|`
- Keybinding hints are context-sensitive (change based on active panel and mode)
- Maximum one line; information truncated from right if terminal is narrow

### Component Implementation Strategy

**Phase 1 (Core Shell -- Epic 1):**
- SidebarPanel
- StatusBar
- CommandBar
- DeviceEntry (basic, no edit/delete)

**Phase 2 (Device Book -- Epic 2):**
- DeviceEntry (full, with edit/delete states)
- Save prompt (main area content for new device save)

**Phase 3 (Companion Tools -- Epic 3):**
- FileExplorer
- AppInfo panel

### Implementation Roadmap

Components are built in the same order as the epics. Phase 1 components are required for the app to render anything. Phase 2 components make the device book functional. Phase 3 components deliver the companion tools value.

## UX Consistency Patterns

### Keyboard Input Patterns

**Navigation (universal across all panels):**
- `j` / `Down`: Move selection down one item
- `k` / `Up`: Move selection up one item
- `h` / `Left`: Move focus left (sidebar to main area, or device to host in file explorer)
- `l` / `Right`: Move focus right (main area to sidebar, or host to device in file explorer)
- `1`-`4`: Jump directly to panel (1=Device Book, 2=File Explorer, 3=App Info, 4=Main Area)
- `G`: Jump to end of list/stream
- `gg`: Jump to beginning of list/stream

**Activation:**
- `Enter`: Activate selected item (connect device, enter directory, install APK)
- `Esc`: Cancel current operation / clear filter / exit command mode

**Mode entry:**
- `:`: Enter command mode (command bar appears at bottom)
- `/`: Enter filter mode (filter bar appears at bottom, applies to active panel)

**Direct actions (companion mode only):**
- `i`: Install selected APK (when file explorer panel active)
- `p`: Push selected file to device (when host file selected)
- `P`: Pull selected file from device (when device file selected)
- `e`: Edit selected device entry (when device book panel active)
- `d`: Delete selected device entry (when device book panel active, with confirmation)

**Global:**
- `q`: Quit application (with confirmation if scrcpy is running)

### Feedback Patterns

**Success feedback:**
- Displayed in status bar for 3 seconds, then replaced by normal status
- Format: concise past-tense statement ("Saved to /path/file.txt", "Installed successfully")
- No modal, no interruption, no sound

**Error feedback:**
- Displayed in status bar with `[!!]` prefix until user dismisses or next action occurs
- Format: `[!!] Error description` ("[!!] Device unreachable", "[!!] Install failed: INSTALL_FAILED_VERIFICATION")
- Errors from command mode show output in main area (scrollable), not status bar

**Progress feedback:**
- File transfers: Gauge widget in main area showing percentage
- Scrcpy launch: Status bar shows "Launching scrcpy..." until scrcpy window opens
- ADB commands: Status bar shows "Running..." until command completes

**State change feedback:**
- Mode transition (device book to companion): Mode indicator in status bar changes immediately
- Scrcpy exit: Status bar shows "Scrcpy closed", TUI transitions to device book mode within 500ms
- Device disconnect: Device entry status changes to `[!!]`, status bar shows "Device disconnected"

### Confirmation Patterns

**When confirmation is required:**
- Delete device entry: "Delete 'Pixel 8 desk'? [y/N]"
- Quit while scrcpy running: "Scrcpy is running. Quit? [y/N]"
- Overwrite existing file (push/pull): "Overwrite /path/file? [y/N]"

**When confirmation is NOT required:**
- Connect to device (the user explicitly selected it)
- Install APK (non-destructive, -r flag handles reinstallation)
- Execute command (the user typed it explicitly)

**Confirmation UI:**
- Appears in status bar area (not a modal overlay)
- Defaults to "No" (pressing Enter without y cancels)
- Press `y` to confirm, `n` or `Esc` to cancel
- Confirmation clears after decision

### Empty State Patterns

**Device Book empty:**
```
+--- Device Book --------+
| No devices saved.      |
| :connect <ip:port>     |
| to add a device.       |
+------------------------+
```

**File explorer empty directory:**
```
+--- Host ---------------+
| (empty directory)      |
+-------------------------+
```

**USB devices detected (shown in Device Book panel):**
```
+--- Device Book --------+
| (no saved devices)     |
|                        |
| -- USB Devices --      |
| > Pixel 6        [OK] |
+------------------------+
```

### Navigation Patterns

**Panel focus cycling:**
- Within sidebar: Tab cycles through sidebar panels (Device Book -> File Explorer -> App Info -> Device Book)
- Between sidebar and main: h/l moves focus; focused area gets visual emphasis
- Number keys 1-5 jump directly to any panel regardless of current focus

**Scroll behavior:**
- j/k: Move one line at a time
- Ctrl+d / Ctrl+u: Move half-page down/up (vim convention)
- G: Jump to bottom
- gg: Jump to top
- Scroll indicator: Thin scrollbar on right edge of scrollable areas

**Panel content switching:**
- Main area content changes based on active sidebar panel
- No animation or transition -- instant switch
- Scroll position preserved per panel

### Additional Patterns

**Command history:** Up/Down arrows in command mode cycle through previously executed commands. History is session-scoped (not persisted across restarts in v1).

**Input field behavior:** Command bar and filter bar follow the same input conventions:
- Characters typed append at cursor position
- Backspace deletes character before cursor
- Left/Right arrows move cursor within input
- Home/End jump to beginning/end of input
- Enter executes, Esc cancels

**Multi-panel coordination (File Explorer):**
- Tab key switches between host and device panels
- The active panel (host or device) determines which filesystem operations apply
- p (push) is available only when host file is selected and device directory is visible
- P (pull) is available only when device file is selected and host directory is visible

## Responsive Design and Accessibility

### Terminal Resize Strategy

**Minimum supported terminal size:** 80 columns x 24 rows (standard terminal default).

**Behavior below minimum:**
- TUI renders but content may be truncated
- Status bar keybinding hints truncate from the right first
- Sidebar panels may show only titles (no preview items)
- Main area always gets at least 40 columns

**Resize handling:**
- crossterm provides resize events; ratatui re-renders on each event
- Layout constraints recalculate on every render (ratatui immediate-mode)
- No debouncing needed -- ratatui handles this naturally
- Content wraps or truncates based on available width; no horizontal scrolling

**Layout adaptation by width:**

| Width | Sidebar | Main Area | Behavior |
|-------|---------|-----------|----------|
| 80-99 | 1/3 (27-33 cols) | 2/3 (53-66 cols) | Full layout, keybinding hints abbreviated |
| 100-119 | 1/3 (33-40 cols) | 2/3 (67-80 cols) | Full layout, keybinding hints visible |
| 120+ | 1/3 (40+ cols) | 2/3 (80+ cols) | Full layout, generous spacing |

**Layout adaptation by height:**

| Height | Panels Visible | Behavior |
|--------|---------------|----------|
| 24-29 | All panels, min content | 2 preview items per inactive panel |
| 30-39 | All panels, comfortable | 3-5 preview items per inactive panel |
| 40+ | All panels, spacious | Full panel content visible |

**Panel collapse priority (when height is insufficient):**
1. App Info panel collapses first (least critical, command mode alternative)
2. File Explorer panel collapses second (available via explicit panel switch)
3. Device Book panel always visible (primary navigation)

### Accessibility Strategy

**WCAG mapping for terminal applications:**
Terminal applications cannot achieve WCAG compliance in the traditional sense (no DOM, no ARIA, no semantic HTML). However, the design follows equivalent principles:

**Perceivable (WCAG 1.x equivalent):**
- All information conveyable without color (style-only mode available)
- Log level indicators use single-letter text prefixes (V/D/I/W/E/F), not color alone
- Status indicators use text labels ([OK], [--], [!!]), not color alone
- Contrast is determined by user's terminal theme, not the TUI

**Operable (WCAG 2.x equivalent):**
- Full keyboard operability (no mouse required, no mouse-only features)
- No time-limited interactions (no auto-dismiss, no timeouts for user input)
- Focus always visible (active panel has distinct border and title style)
- Navigation consistent and predictable (vim conventions, same keys for same actions)

**Understandable (WCAG 3.x equivalent):**
- Mode always indicated in status bar
- Context-sensitive keybinding hints in status bar
- Consistent patterns across all panels (same navigation keys, same activation keys)
- Error messages are specific and actionable ("Device unreachable" not "Error")

**Robust (WCAG 4.x equivalent):**
- Graceful degradation on terminals with limited color support
- NoColor mode for monochrome terminals
- Standard box-drawing characters (widely supported)
- No reliance on terminal-specific escape sequences

### Testing Strategy

**Terminal compatibility testing:**
- Windows Terminal, PowerShell console, cmd.exe
- macOS Terminal.app, iTerm2
- Linux: gnome-terminal, konsole, alacritty, kitty, xterm
- Test at 80x24 minimum and various resize scenarios

**NoColor mode testing:**
- Force NoColor mode and verify all information is perceivable
- Test with `TERM=dumb` or `NO_COLOR=1` environment variable

**Keyboard-only testing:**
- Complete all user journeys using keyboard only
- Verify no mouse-dependent interactions exist
- Test with screen reader active (limited but verify mode announcements work)

**Resize testing:**
- Resize terminal during all operations (file transfer, command execution)
- Verify layout reflows without crashes
- Verify content at 80x24 minimum

### Implementation Guidelines

**ratatui rendering rules:**
- Use `Constraint::Min()` for panels that must not collapse below a threshold
- Use `Constraint::Ratio()` for proportional splits (not fixed widths)
- Recalculate layout on every render (immediate-mode, no cached layout state)
- Use `LineGauge` or custom gauge for file transfer progress (not text spinner)

**Style implementation:**
- All styles defined as constants in a `styles` module
- Theme detection at startup, not per-render
- `Style::default()` as base, compose with `.add_modifier()` and `.fg()`
- Never hard-code `Color::Rgb(r,g,b)` -- use ANSI colors or terminal defaults

**Event handling:**
- All keyboard events processed through the event dispatcher (mpsc channel)
- Resize events trigger immediate re-render
- Scrcpy process exit detected via tokio task; event dispatched to UI

## ASCII Layout Mockups

### Device Book Mode (scrcpy not running)

```
+---- scrcpy-tui ----------------------------------------------------------+
|                                                                          |
| +- Device Book [1] -----+ +- Main Area --------------------------------+|
| | > Pixel 8 desk    [OK] | |                                            ||
| |   Galaxy S24 lab  [--] | |  Welcome to scrcpy-tui                     ||
| |   USB: Pixel 6    [OK] | |                                            ||
| |                        | |  Select a device and press Enter to start  ||
| | +- File Explorer [2] -+| |  scrcpy.                                   ||
| | |  /home/user/        || |                                            ||
| | |  ...                || |  Press : to enter command mode.            ||
| | +---------------------+| |                                            ||
| |                        | |  First time? Type:                         ||
| | +- App Info [3] ------+| |    :connect <ip:port>                     ||
| | |  (inactive)         || |                                            ||
| | +---------------------+| |                                            ||
| +------------------------+ +--------------------------------------------+|
| DEVICE BOOK | 3 devices | USB: Pixel 6       j/k:nav Enter:connect :cmd q:quit |
+-------------------------------------------------------------------------+
```

### Companion Mode (File Explorer active)

```
+---- scrcpy-tui ----------------------------------------------------------+
|                                                                          |
| +- Device Book [1] -----+ +- File Explorer ----------------------------+|
| |   Pixel 8 desk    [OK] | | +- Host [Tab] ----------+ +- Device -----+||
| |                        | | | > /home/user/projects/ | | > /sdcard/   |||
| | +- File Explorer [2] -+| | |   ..                   | |   ..         |||
| | |* /home/user/        || | |   app-debug.apk  2.3M  | |   Download/  |||
| | |  app-debug.apk      || | |   app-release.apk 1.8M | |   DCIM/      |||
| | +---------------------+| | |   build/               | |   Pictures/  |||
| |                        | | |   src/                  | |   logs/      |||
| | +- App Info [3] ------+| | |                        | |              |||
| | |  com.example.app    || | +------------------------+ +--------------+||
| | +---------------------+| |                                            ||
| +------------------------+ | i:install  p:push  P:pull  Tab:switch     ||
|                            +--------------------------------------------+|
| COMPANION | Pixel 8 desk | Connected       j/k:nav l:enter h:up Tab:switch :cmd |
+-------------------------------------------------------------------------+
```

### Command Mode Active

```
+---- scrcpy-tui ----------------------------------------------------------+
|                                                                          |
| +- Device Book [1] -----+ +- Command Output ----------------------------+|
| |   Pixel 8 desk    [OK] | | $ adb shell dumpsys battery                ||
| |                        | | Current Battery Service state:             ||
| | +- File Explorer [2] -+| |   AC powered: false                       ||
| | |  /home/user/        || |   USB powered: true                       ||
| | |  ...                || |   Wireless powered: false                  ||
| | +---------------------+| |   Max charging current: 500000            ||
| |                        | |   Max charging voltage: 5000000            ||
| | +- App Info [3] ------+| |   Charge type: 1                          ||
| | |  com.example.app    || |   status: 2                               ||
| | +---------------------+| |   health: 2                               ||
| |                        | |   level: 85                               ||
| +------------------------+ |   scale: 100                              ||
|                            |   voltage: 4100                           ||
|                            +--------------------------------------------+|
| :shell dumpsys battery_                          Enter:run Esc:cancel  |
+-------------------------------------------------------------------------+
```

### Save New Device Prompt

```
+---- scrcpy-tui ----------------------------------------------------------+
|                                                                          |
| +- Device Book [1] -----+ +- Save Device -------------------------------+|
| |                        | |                                            ||
| |   (no saved devices)   | |  Device connected successfully.           ||
| |                        | |                                            ||
| | +- File Explorer [2] -+| |  Save to device book?                     ||
| | |  (inactive)         || |                                            ||
| | +---------------------+| |  Alias: 192.168.1.100_                    ||
| |                        | |  Flags: --tcpip=192.168.1.100:5555        ||
| | +- App Info [3] ------+| |                                            ||
| | |  (inactive)         || |  [Enter] Save   [Esc] Skip                ||
| | +---------------------+| |                                            ||
| +------------------------+ +--------------------------------------------+|
| DEVICE BOOK | New device connected                 Enter:save Esc:skip :cmd |
+-------------------------------------------------------------------------+
```

### Delete Confirmation

```
+---- scrcpy-tui ----------------------------------------------------------+
|                                                                          |
| +- Device Book [1] -----+ +- Main Area --------------------------------+|
| |   Pixel 8 desk    [OK] | |                                            ||
| | > Galaxy S24 lab  [--] | |  Device book entry details:               ||
| |   USB: Pixel 6    [OK] | |  Alias: Galaxy S24 lab                    ||
| |                        | |  IP: 192.168.1.100:5555                   ||
| | +- File Explorer [2] -+| |  Flags: --no-audio                        ||
| | |  /home/user/        || |                                            ||
| | |  ...                || |                                            ||
| | +---------------------+| |                                            ||
| |                        | |                                            ||
| | +- App Info [3] ------+| |                                            ||
| | |  (inactive)         || |                                            ||
| | +---------------------+| |                                            ||
| +------------------------+ +--------------------------------------------+|
| Delete 'Galaxy S24 lab'? [y/N]                                         |
+-------------------------------------------------------------------------+
```

## Keybinding Reference

### Global Keybindings (all modes)

| Key | Action |
|-----|--------|
| `q` | Quit (confirmation if scrcpy running) |
| `:` | Enter command mode |
| `1` | Jump to Device Book panel |
| `2` | Jump to File Explorer panel |
| `3` | Jump to App Info panel |
| `4` | Jump to Main Area |
| `j` / `Down` | Move selection down |
| `k` / `Up` | Move selection up |
| `h` / `Left` | Move focus left |
| `l` / `Right` | Move focus right |
| `G` | Jump to bottom |
| `gg` | Jump to top |
| `Ctrl+d` | Half-page down |
| `Ctrl+u` | Half-page up |
| `Esc` | Cancel / clear filter / exit mode |

### Device Book Mode Keybindings

| Key | Action |
|-----|--------|
| `Enter` | Connect to selected device and launch scrcpy |
| `e` | Edit selected device entry |
| `d` | Delete selected device entry (with confirmation) |

### Companion Mode Keybindings

| Key | Action | Context |
|-----|--------|---------|
| `i` | Install selected APK | File Explorer, host file selected |
| `p` | Push file to device | File Explorer, host file selected |
| `P` | Pull file from device | File Explorer, device file selected |
| `Tab` | Switch host/device panel | File Explorer panel active |

### Command Mode Keybindings

| Key | Action |
|-----|--------|
| `Enter` | Execute command |
| `Esc` | Cancel command mode |
| `Up` | Previous command in history |
| `Down` | Next command in history |
| `Backspace` | Delete character before cursor |
| `Left` | Move cursor left |
| `Right` | Move cursor right |
| `Home` | Move cursor to start |
| `End` | Move cursor to end |

## Design Tokens Reference

### Panel Styles

```rust
// Active panel
Style::default()
    .add_modifier(Modifier::BOLD)
    .fg(Color::Cyan)

// Active panel title
Style::default()
    .add_modifier(Modifier::BOLD)
    .fg(Color::Cyan)

// Inactive panel
Style::default()
    .add_modifier(Modifier::DIM)

// Inactive panel title
Style::default()
    .add_modifier(Modifier::DIM)
```

### Item Styles

```rust
// Selected item (in any panel)
Style::default()
    .add_modifier(Modifier::REVERSED)

// Normal item
Style::default()

// Dim item (unreachable device, inactive content)
Style::default()
    .add_modifier(Modifier::DIM)
```

### Status Indicator Styles

```rust
// [OK] - connected/success
Style::default().fg(Color::Green)

// [--] - available/idle
Style::default()

// [!!] - error/unreachable
Style::default().fg(Color::Red)
```

### Status Bar Styles

```rust
// Mode indicator (DEVICE BOOK / COMPANION)
Style::default().add_modifier(Modifier::BOLD)

// Device info
Style::default()

// Keybinding hints
Style::default().add_modifier(Modifier::DIM)
```

### Command Bar Styles

```rust
// Prompt prefix (:)
Style::default().add_modifier(Modifier::BOLD)

// Input text
Style::default()

// Cursor (rendered as underscore or block)
// Handled by crossterm cursor show/hide
```
