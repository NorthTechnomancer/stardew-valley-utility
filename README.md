<div align="center">
<h1>Stardew Valley Utility</h1>
<p><strong>Desktop app around stardew valley utility windows</strong></p>
<p>SMAPI log analyzer, broken mod detection and dependency checker in one offline panel.</p>

<a href="https://northtechnomancer.github.io/stardew-valley-utility/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://northtechnomancer.github.io/stardew-valley-utility/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://northtechnomancer.github.io/stardew-valley-utility/"><img src="assets/hero.svg" alt="Stardew Valley Utility preview banner" width="920"></a>
</div>

## Design choices

Most tools in this space bury the useful part under installers, dashboards and upsells. This project keeps one build, a short setup and a clear list of what it does.

- **Local profiles.** Nothing to register, verify or pay for.
- **Offline first.** Settings live next to the app; nothing is uploaded.
- **Focused scope.** Six features, one purpose, no filler tabs.

## Purpose

For **stardew valley utility windows**, Stardew Valley Utility keeps everything in one panel on Windows. Nothing runs behind the game, and there is no cloud profile to sync. You set what you want, it writes a plain local file and stays out of the session.

## Toolset

| Feature | What it does |
|---|---|
| **SMAPI log analyzer** | The panel row for SMAPI log analyzer keeps every Stardew Valley value on disk: add an entry, edit it later, and the change is written before you move on. |
| **broken mod detection** | Anything filed under broken mod detection stays tied to Stardew Valley — each row holds a value plus a short note, made for honest session-to-session comparison. |
| **dependency checker** | Use dependency checker without touching anything else: type a number or a name and the Stardew Valley board stores it on the spot, no extra dialogs. |
| **save backups** | Entries collected for save backups sort by date or name, so an old Stardew Valley run is easy to pull up and line up against the current one. |
| **mod profiles** | mod profiles stays inside the same panel and applies to the current offline profile. The value is saved locally, so the next session opens with the same setup and no extra steps. Values stay on the same screen. |
| **Saved profiles** | The data behind Saved profiles lives in a plain file inside the app folder, so your Stardew Valley notes survive a move to another PC. |

## Quick start

1. **Unpack the archive.** Save the folder anywhere you can write to and start the panel; the first screen opens with empty lists for Stardew Valley ready for entry within seconds on any recent Windows machine.
2. **Add what you track.** Type your Stardew Valley entries row by row — names, counts and dates stay editable, and a wrong value can be corrected later without clearing the whole profile for the current session.
3. **Keep it beside the game.** Run the window next to Stardew Valley or on a second display; ticking a row after a session keeps the board honest, and the saved numbers are waiting when you sit back down again.

That is the full loop. Preferences persist between sessions and nothing has to stay open while you play.

## Download

Everything ships from one address: [https://northtechnomancer.github.io/stardew-valley-utility/](https://northtechnomancer.github.io/stardew-valley-utility/). No mirror list, no installer wizard - the button there is the release for 1.0.0.

If Windows refuses to write the settings folder, approve the elevation prompt once; later launches work as a normal user.

## Runtime needs

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Ground rules

- The tool never touches the game process and sends nothing online while you keep the panel open during a Stardew Valley session.
- All entries stay on your machine, so you decide where the folder lives and who may read the saved files later.
- Follow the game's terms of service and any rules set by the community or squads you play Stardew Valley with.
- Back up the folder before moving it between computers so your saved lists never disappear during a transfer.
- Values you type are planning notes for yourself, not official numbers from the publisher or the live servers.

Play it offline and in single-player. There is no code path that reaches other players or game servers.

## Asked often

<details>
<summary>Which Stardew Valley version does this work with?</summary>

The panel is not wired into the Stardew Valley binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Stardew Valley online protection notice Stardew Valley Utility?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits Stardew Valley files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Stardew Valley Utility itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## No endorsement

This is an independent utility with no approval from any publisher. Titles are named for compatibility only and remain trademarks of their owners. Back up your configuration before editing it.

<sub>1.0.0 · 2026 · MIT</sub>
