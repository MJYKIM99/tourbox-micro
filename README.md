<p align="center">
  <img src="Resources/AppIcon.png" width="128" height="128" alt="TourBox Micro icon">
</p>

<h1 align="center">TourBox Micro</h1>

<p align="center">
  Turn a TourBox Elite into a tactile control surface for Codex on macOS.
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/MJYKIM99/tourbox-micro/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/MJYKIM99/tourbox-micro/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/MJYKIM99/tourbox-micro/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/MJYKIM99/tourbox-micro?display_name=tag&sort=semver"></a>
  <img alt="macOS 14+" src="https://img.shields.io/badge/macOS-14%2B-111111?logo=apple">
  <img alt="Swift 6" src="https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-2F855A"></a>
  <img alt="Public beta" src="https://img.shields.io/badge/status-public_beta-2563EB">
</p>

TourBox Micro is a native macOS bridge between TourBox Console's Max/MSP
events and the Codex desktop app. It combines tactile shortcuts, six stable
task slots, a live glass-light HUD, push-to-talk, Codex deep links, and local
lifecycle persistence in one small menu-bar app.

> [!IMPORTANT]
> TourBox Micro is an independent public beta. It is not affiliated with or
> endorsed by TourBox Tech or OpenAI. Version **0.11.0 (Build 21)** is tested
> with TourBox Elite, TourBox Console 5.2.6, macOS 14 or later, and the
> November 2026 Codex desktop build (`26.1103.60933`). The compatibility audits
> are recorded in
> [Docs/CODEX-COMPATIBILITY-AUDIT-2026-11.md](Docs/CODEX-COMPATIBILITY-AUDIT-2026-11.md)
> and [Docs/CODEX-COMPATIBILITY-AUDIT-2026-09.md](Docs/CODEX-COMPATIBILITY-AUDIT-2026-09.md).

<p align="center">
  <img src="Docs/Images/glass-lights-hud.jpg" width="322" alt="Six independent glass status lights showing completed and running Codex tasks">
</p>

<p align="center"><sub>Independent state-colored glass lights: no enclosing background plate and no continuous idle animation.</sub></p>

## November 2026 Codex compatibility

[TourBox Micro 0.11.0](https://github.com/MJYKIM99/tourbox-micro/releases/tag/v0.11.0)
restores recent-chat cycling and push-to-talk dictation on TourBox Elite.
Quick Chat now opens Codex's Show Mini overlay, and 15 more actions are
available in **Settings → Control Mapping**.

After upgrading, select **Settings → Overview → Reinstall Codex Integration**,
then restart Codex once to load the updated shortcuts. The release is
source-only; see [Quick start](#quick-start) to build it locally.

## Highlights

| Capability | What it provides |
|---|---|
| Six stable task slots | Priority, recent, or pinned ordering without lights constantly jumping between tasks |
| Native HUD | A compact six-light glass HUD or a detailed list; hover for context and click to open the task |
| Direct task navigation | Open the exact Codex task through `codex://threads/<id>` from hardware or HUD |
| Tactile Codex controls | Approve, reject, search, model picker, independent chat, review panel, and more |
| Frontmost-app actions | Copy, paste, and screenshot stay in the app you are currently using |
| True push-to-talk | Short press starts voice input and release stops it using real press/release events |
| Local state recovery | SQLite persistence plus bounded rollout-tail recovery after relaunch |
| Hook-driven status | Interrupted turns return to idle, and completed turns show their final message immediately |
| Native settings and diagnostics | Configure mappings, HUD behavior, launch at login, permissions, and integrations |
| Guided bilingual setup | English and Simplified Chinese UI with a first-run Codex → Hooks → Accessibility → preset assistant |
| Energy-aware runtime | Native SQLite, bounded background reconciliation, deduplicated rendering, and no hidden-window animation |

## How it works

```mermaid
flowchart LR
    TB["TourBox Elite"] --> TC["TourBox Console<br/>Max/MSP preset"]
    TC -->|"TCP 127.0.0.1:50500"| APP["TourBox Micro"]
    APP --> ROUTER["Input and modifier routing"]
    ROUTER --> CODEX["Codex desktop<br/>Deep links and shortcuts"]

    HOOKS["Codex lifecycle hooks"] -->|"Authenticated HTTP<br/>127.0.0.1:50501"| STATUS["State store and slot resolver"]
    DB["Newest Codex state_N.sqlite<br/>Bounded rollout tails"] --> STATUS
    STATUS --> HUD["Six-task HUD"]
    APP --> HUD
```

Both runtime listeners bind to loopback only. TourBox Micro does not expose a
LAN or internet-facing control service.

## Requirements

- macOS 14 or later
- TourBox Elite
- TourBox Console 5.2.6 or a compatible release
- ChatGPT for macOS with Codex available
- Xcode or a Swift 6 toolchain for source builds
- Accessibility permission for synthesized keyboard and scroll events

Other TourBox models and Console releases may work, but are not yet part of the
tested compatibility matrix.

## Quick start

### 1. Clone and test

```sh
git clone https://github.com/MJYKIM99/tourbox-micro.git
cd tourbox-micro
swift test
```

### 2. Build and install

```sh
./Scripts/build-app.sh --install
open "/Applications/TourBox Micro.app"
```

On first launch, Setup Assistant walks through Codex detection, authenticated
hooks, Accessibility permission, and the TourBox preset. Rerun it at any time
from the menu-bar app.

The build script preserves the Apple Development identity of an existing
`/Applications/TourBox Micro.app`; on first install it selects the first
available development identity. Override it when needed:

```sh
TOURBOX_SIGNING_IDENTITY="Apple Development: Your Name (TEAMID)" \
  ./Scripts/build-app.sh --install
```

If no development identity is available, the script uses an ad-hoc signature.
That is suitable for evaluation, but macOS may request Accessibility permission
again after a rebuild. Use a stable identity for daily use. You can request
ad-hoc signing explicitly with `TOURBOX_SIGNING_IDENTITY="-"`.

### 3. Install the Codex integration

Open **Settings → Overview → Reinstall Codex Integration**, or run:

```sh
"/Applications/TourBox Micro.app/Contents/MacOS/TourBoxMicro" --install
```

The installer merges its entries into `~/.codex/hooks.json` and
`~/.codex/keybindings.json`. It creates timestamped backups before changing
either file and leaves unrelated entries intact. Lifecycle requests carry a
per-install token stored locally with owner-only file permissions.

### 4. Generate and import the TourBox preset

Import TourBox Console's Max/MSP template once so Console can adapt it to the
connected device. Then generate the C1/C2-corrected preset from that adapted
source:

```sh
python3 Scripts/generate-tourbox-preset.py \
  --source "/path/to/your/device-adapted-Max-MSP-preset" \
  --name "Codex Micro Advanced" \
  "dist/Codex Micro Advanced.tb"
```

Import the generated `.tb` file and associate it with the ChatGPT app. The
generator reads the source preset and writes a new file; it does not modify the
source preset or TourBox Console's database. See
[the preset guide](Docs/TOURBOX_PRESET.md) for the full setup.

## Default controls

### Base layer

| TourBox control | Default action |
|---|---|
| Knob rotate | Decrease / increase reasoning effort (`F17` / `F16`; record once in Codex) |
| Knob press | Open model picker |
| Scroll wheel | Scroll the current conversation |
| Scroll press | Jump to the latest message |
| Dial rotate | Previous / next assigned task |
| Dial press | Search all chats |
| Top | New independent chat |
| Tall | Approve or send |
| Side | Reject or cancel |
| Short hold | Push-to-talk; release stops voice input |
| C1 / C2 | Copy / paste in the frontmost app |
| Up | Screenshot utility (`⇧⌘2`) |
| Right / Left | Next / previous recently viewed chat |
| Down | Toggle review panel |
| Tour tap | Show or hide the HUD |

### Tour modifier layer

| Combination | Action |
|---|---|
| Tour + Knob press | Quick chat |
| Tour + Scroll press | Find in current chat |
| Tour + Dial press | Open command menu |
| Tour + Top | Search project files |
| Tour + C1 / C2 / Up / Right / Down / Left | Open task slots 1–6 |

Every press action except the fixed Short and Tour behaviors can be changed in
**Settings → Control Mapping** without regenerating the TourBox preset.

Control Mapping also exposes additional Codex shortcuts beyond the default
mapping: next task needing attention (`⌥⌘A`), copy task link (`⌥⌘L`), toggle
bottom panel (`⌘J`), open browser tab (`⌘T`), previous/next sidebar item
(`⌥⌘[` / `⌥⌘]`), previous/next tab (`⇧⌘[` / `⇧⌘]`), toggle terminal (``⌃` ``),
step workspace layout (`⇧⌘B`), show full view (`⇧⌘F`), open side chat (`⌥⌘S`),
archive current chat (`⇧⌘A`), pin/unpin current chat (`⌥⌘P`), copy working
directory (`⇧⌘C`), copy last code block (`⇧⌘;`), toggle voice mode (`⌃⇧V`),
Spotlight search (`⌥K`), and screenshot to current chat (`⌃⇧4`). The installer
manages `F13`–`F15` (Fast, Plan, Fork), `F18` (`searchChats`), `F19` / `F20`
(`nextRecentThread` / `previousRecentThread`), and `⌃⇧D` (`globalDictationHold`)
because Codex does not assign default keys to those commands.

## HUD and task slots

Choose between two HUD styles in Settings:

- **Glass lights** — six compact status lights near the lower-left corner.
- **Detailed list** — six task rows near the upper-right corner.

| Color | State | Motion |
|---|---|---|
| Gray | Unassigned or inactive | Still |
| White | Assigned and idle | Still |
| Blue | Codex is running | Still state illumination |
| Green | Completed | One rounded status-transition burst |
| Amber | Waiting for confirmation or input | Still attention color |
| Red | Error | One restrained shake on transition |

Hover a light to see the task title, project folder, state, and latest visible
assistant update. Click the light or hover card to open that task in Codex.
One-shot transition and hover feedback respects macOS Reduce Motion and can
also be disabled in Settings. State illumination remains visible either way.

Slot ordering is deterministic:

- **Priority** puts input requests, errors, unread completions, and running work first.
- **Recent** follows Codex recency while preserving a stable assignment when possible.
- **Pinned** favors pinned Codex tasks before filling remaining slots by recency.

## Performance

Version 0.8.0 moves recurring Codex database and rollout work off the main
actor, coalesces refreshes, skips unchanged HUD renders, and destroys hidden
window trees instead of leaving them alive. The six lights share one masked
native glass plane and use static state illumination instead of continuous
per-light shimmer or breathing timelines.

Version 0.8.1 also fingerprints the Codex database and its WAL sidecar before
polling, so an unchanged database no longer gets reopened and decoded every
cycle. Unknown hook thread IDs trigger immediate discovery, while a tolerant
fifteen-second poll remains as a fallback while hooks are healthy. Missing or
stale hooks automatically restore five-second discovery, preserving standalone
behavior. Rollout summaries are bounded to the recent-thread window.

During manual diagnosis on an Apple M5 Pro MacBook Pro with a visible six-light
HUD and several active tasks, 15 one-second process samples averaged **1.21% app
CPU** after the change. The continuously animated implementations observed
during the investigation averaged between **6.08% and 14.64%**. This is a
workload-specific diagnostic result rather than a portable benchmark; task mix,
display refresh rate, macOS, and hardware affect the result. The implementation
and measurement notes are documented in [Docs/PERFORMANCE.md](Docs/PERFORMANCE.md).

A v0.8.1 follow-up reduced a comparable periodic-refresh sample from **0.80%**
to **0.16% average app CPU** by combining database/WAL fingerprints, hook-driven
thread discovery, and an adaptive fallback. See the performance notes for the
sampling conditions and limitations.

## Local data and privacy

TourBox Micro stores lifecycle metadata in:

```text
~/Library/Application Support/TourBox Micro/status.sqlite3
```

The authenticated loopback hook token is stored separately at
`~/Library/Application Support/TourBox Micro/hook-token` with `0600`
permissions. It is used only between the installed Codex hook commands and the
local listener.

The database contains task IDs, working directories, lifecycle states,
timestamps, and completion acknowledgement. The latest visible progress is
read from a bounded rollout-file tail and kept in memory; complete prompts,
responses, reasoning content, clipboard data, and TourBox input are not stored
by TourBox Micro or uploaded anywhere.

Read [PRIVACY.md](PRIVACY.md) for the complete data boundary and
[SECURITY.md](SECURITY.md) for vulnerability reporting.

## Diagnostics

Open Settings from the menu-bar dial icon or press `⌘,`. The Diagnostics page
checks the TourBox connection, loopback listeners, Codex database, hooks,
keybindings, Accessibility permission, local state database, and login item.

The same checks are available from Terminal without changing configuration:

```sh
"/Applications/TourBox Micro.app/Contents/MacOS/TourBoxMicro" --doctor
```

## Development

```sh
# Debug build and all tests
swift test

# Release app bundle without installing
./Scripts/build-app.sh

# Release build, sign, verify, and install
./Scripts/build-app.sh --install

# Open Settings directly
open "/Applications/TourBox Micro.app" --args --settings

# Reopen Setup Assistant
open "/Applications/TourBox Micro.app" --args --onboarding
```

Releases are currently source-only. The project does not publish development-
signed or unnotarized application bundles. See
[Docs/RELEASING.md](Docs/RELEASING.md) for the release checklist and the binary
distribution requirements.

The test suite covers protocol decoding, modifier routing, configurable
mappings, authenticated and bounded hook parsing and event classification,
message summarization, configuration merging, database-version discovery,
persistence, rollout recovery, display-text cleanup, slot ordering, status
transitions, and localization integrity.

```text
tourbox-micro/
├── Docs/                       TourBox preset and hardware mapping docs
├── Resources/                  Info.plist and app icon
├── Scripts/                    Build, preset generation, and diagnostics
├── Sources/
│   ├── TourBoxCore/            Protocol, routing, state, slots, configuration
│   └── TourBoxMicro/           AppKit/SwiftUI app, HUD, settings, local servers
├── Tests/TourBoxCoreTests/     Swift Testing suite
├── Package.swift
└── THIRD_PARTY_NOTICES.md
```

## Troubleshooting

<details>
<summary>TourBox Console does not connect</summary>

Confirm TourBox Micro is running. In TourBox Console, switch to another preset
and back to the Codex preset. Diagnostics should report that
`127.0.0.1:50500` is listening.

</details>

<details>
<summary>Rotating the knob does not change reasoning effort</summary>

In Codex **Settings → Keyboard Shortcuts**, record “increase reasoning effort”
and “decrease reasoning effort.” Rotate the knob one step right for `F16` and
one step left for `F17` while each recorder is active.

</details>

<details>
<summary>Accessibility permission keeps disappearing</summary>

Use one consistently signed copy at `/Applications/TourBox Micro.app`. Avoid
running duplicate builds with the same bundle identifier. Ad-hoc builds are
useful for evaluation but are not recommended for permanent input permission.

</details>

<details>
<summary>The HUD has state, but hardware input does nothing</summary>

HUD state and TourBox input are independent paths. Check the TourBox TCP
connection and Accessibility permission separately in Diagnostics.

</details>

## Contributing

Contributions for additional TourBox models, Console versions, Codex changes,
accessibility, tests, and documentation are welcome. Start with
[CONTRIBUTING.md](CONTRIBUTING.md). Please keep personal Codex databases,
rollouts, exported configuration, signing files, and device logs out of issues
and commits. User-facing changes are tracked in [CHANGELOG.md](CHANGELOG.md).

## Third-party software

Runtime dependencies and their licenses are recorded in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). TourBox Micro's implementation
is independent; no source code from the interoperability projects reviewed
during research is included here.

## License

TourBox Micro is available under the [MIT License](LICENSE).
