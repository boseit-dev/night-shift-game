<p align="center"><a href="https://nightshiftgame.vercel.app"><img src=".github/banner.jpg" alt="Night Shift: A first-person psychological horror game. Work seven night shifts alone at a gas-station store." width="100%"></a></p>

<p align="center"><b>A free desktop game for Windows and macOS by <a href="https://boseitstudio.vercel.app">Boseit Studio</a>.</b> It is not a browser game.</p>
<p align="center"><a href="https://nightshiftgame.vercel.app"><b>Website</b></a> · <a href="https://nightshiftgame.vercel.app/download"><b>Download</b></a> · <a href="https://boseit.itch.io/night-shift"><b>itch.io</b></a> · <a href="https://www.youtube.com/watch?v=raUlHeD5dM8"><b>Trailer</b></a> · <a href="https://github.com/boseit-dev/boseit-builds/releases?q=night-shift"><b>All releases</b></a></p>

> [!NOTE]
> This is the public showcase for Night Shift. The game is free to play but it is not open source: the source code is private, and this repository holds no game code. Downloads come from [boseit-builds](https://github.com/boseit-dev/boseit-builds).

## Download

Latest version: **<!-- sync:version:night-shift -->1.1.3<!-- /sync -->**, released <!-- sync:date:night-shift -->7 December 2026<!-- /sync -->.

<!-- sync:downloads:night-shift -->
| Build | Download | Size |
|---|---|---|
| Windows (64-bit, zip) | [NightShift-1.1.3-windows-x64.zip](https://github.com/boseit-dev/boseit-builds/releases/download/night-shift-1.1.3/NightShift-1.1.3-windows-x64.zip) | 251 MB |
| macOS, Apple silicon (zip) | [NightShift-1.1.3-macos-arm64.zip](https://github.com/boseit-dev/boseit-builds/releases/download/night-shift-1.1.3/NightShift-1.1.3-macos-arm64.zip) | 214 MB |
| macOS, Intel (zip) | [NightShift-1.1.3-macos-x64.zip](https://github.com/boseit-dev/boseit-builds/releases/download/night-shift-1.1.3/NightShift-1.1.3-macos-x64.zip) | 222 MB |
<!-- /sync -->

Installed copies update themselves. Installing steps are [below](#installing).

<details><summary>SHA-256 checksums</summary>

<!-- sync:checksums:night-shift -->
| File | SHA-256 |
|---|---|
| `NightShift-1.1.3-windows-x64.zip` | `67fae7b73b22fa9de6395ea243432a20e55e26e754d3aa1b70491ac51dbbf858` |
| `NightShift-1.1.3-macos-arm64.zip` | `3d4a427f45c0d6be657fc072875aa0849d26b0f48d591524a6f303f8d3877234` |
| `NightShift-1.1.3-macos-x64.zip` | `d0526652bcbf3b19bd01ae029075a14236de96522cce66f4dc58ba5db2c7e5e6` |
<!-- /sync -->

To check a download on a Mac, run `shasum -a 256` followed by the file name in Terminal. On Windows, run `certutil -hashfile` followed by the file name and `SHA256` in Command Prompt. The result should match the table.
</details>

## Trailer

<a href="https://www.youtube.com/watch?v=raUlHeD5dM8"><img src="https://img.youtube.com/vi/raUlHeD5dM8/maxresdefault.jpg" alt="Night Shift official trailer on YouTube" width="100%"></a>

## Screenshots

<img src="screenshots/01-store-at-night.jpg" alt="Night Shift: store at night" width="49%"> <img src="screenshots/02-checkout-counter.jpg" alt="Night Shift: checkout counter" width="49%"> <img src="screenshots/03-cctv-figure.jpg" alt="Night Shift: cctv figure" width="49%"> <img src="screenshots/04-power-cut-flashlight-hud.jpg" alt="Night Shift: power cut flashlight hud" width="49%"> <img src="screenshots/05-serving-customer-hud.jpg" alt="Night Shift: serving customer hud" width="49%"> <img src="screenshots/06-snack-aisle-and-counter.jpg" alt="Night Shift: snack aisle and counter" width="49%">

<img src="screenshots/night-shift-gameplay-1.gif" alt="Night Shift gameplay clip 1" width="49%"> <img src="screenshots/night-shift-gameplay-2.gif" alt="Night Shift gameplay clip 2" width="49%">

**Content warning:** contains graphic violence, blood and disturbing imagery. Not suitable for children.

**Night Shift** is a free downloadable desktop game for Windows and macOS by Boseit Studio. It is not a browser game. It is a single-player, first-person psychological horror game.

You work the 11 PM to 6 AM shift alone at ALL-NITE MART #217, a gas-station store on Route 9. Serve the customers, do your jobs and watch the cameras. It starts out as a normal shift. Then it isn't. The story runs across seven nights and has six endings.

## Features
- Seven nights and six endings
- Store jobs every night: restocking, cleaning, coffee, deliveries, inventory and locking up
- Customers with 12 hidden personalities, from friendly to dangerous
- Around 45 conversation topics, with replies that change with each customer
- Six CCTV cameras on two monitors
- A flashlight with a draining battery, stamina, crouching and hiding places
- An itemised pay slip each night, spent on upgrades between shifts
- Customer voices generated on your computer, with no internet needed
- A Camera Motion setting that can turn off screen shake and lightning flashes

## Multiplayer

Night Shift is single player only.

## Platforms and system requirements
- **Windows:** Windows 10 or 11, 64-bit (x64), with a WebGL 2 capable GPU and up-to-date drivers.
- **macOS:** macOS 12 Monterey or later, on Apple silicon or Intel (separate downloads).
- **Storage:** about 450 MB for the game, plus room for the download while you unzip it.
- **Internet:** not needed to play. It is used for signing in, cloud saves, updates and bug reports.
- Linux and phones aren't supported.

## Controls
- Move: W A S D. Look: mouse. Sprint: Shift. Crouch: Ctrl or C
- Interact: E (hold E to lock doors, clean, hide or restock)
- Flashlight: F. Show shift tasks: hold Tab. Drop what you're carrying: Q
- Swing the bat: left click. Dialogue options: 1 to 4 or Up / Down
- Switch security cameras: 1 to 6 or A / D. Pause: Esc

Xbox, PlayStation and Steam Deck controllers work, including in the menus. The full list is under Controls in the game's menus.

## Accessibility
- The Camera Motion setting can turn off screen shake and lightning flashes.
- Settings has three shift lengths, and the clock speeds up once every job is done.
- You can pick a lower Quality preset or Resolution Scale, or turn Shadows off.
- Xbox, PlayStation and Steam Deck controllers work, including in the menus.

## Installing

Night Shift isn't code-signed or notarised, so Windows SmartScreen and macOS each show a warning the first time you open it. That means the file has no publisher certificate, not that a problem was found. You only need to approve it once.

### Mac
- Double-click the .zip (Apple silicon or Intel) and move Night Shift into Applications.
- Open it once. macOS says it can't check the app.
- Go to System Settings, then Privacy & Security, scroll down and click Open Anyway.

### Windows
- Right-click the .zip and choose Extract All, then put the folder anywhere you like.
- Run NightShift.exe.
- If SmartScreen shows "Windows protected your PC", click More info, then Run anyway.

## Content warnings

Night Shift is a horror game with graphic violence, blood and disturbing imagery. It is not suitable for children.

## FAQ

### Is it free?

Yes. Download it from the official download page.

### Is it a browser game?

No. It is a downloadable desktop game for Windows and macOS. There is no Linux or phone version.

### Why does my Mac or PC warn me?

The Windows files are not code-signed and the Mac app is ad-hoc signed only, not notarised. On Mac, open the app once, then go to System Settings → Privacy & Security and click Open Anyway. On Windows, click More info, then Run anyway. You only need to do this once.

### Do I need an account or internet?

No. The whole game works offline, including the character voices. A free Boseit account adds cloud saves for your story progress, settings and achievements.

### How long is a night?

A shift runs from 11 PM to 6 AM in a few real minutes. Settings has three shift lengths.

### Does it update itself?

The game checks for a new version when it starts. On a Mac it downloads and installs the update itself. On Windows it opens the official download.

### Where are my saves?

On a Mac: ~/Library/Application Support/Boseit Studio/Night Shift/saves. On Windows: %APPDATA%\Boseit Studio\Night Shift\saves. If you are signed in, they are in the cloud too. Deleting the game does not delete them.

## Free Boseit account

The game works fully offline. A free Boseit account adds cloud saves for your story progress, settings and achievements.

## Support and bug reports

In the game, use the main menu, the pause menu or Settings → Report a bug. This attaches your game version. You can also use the [Night Shift support page](https://nightshiftgame.vercel.app/support) or the [Boseit Studio support page](https://boseitstudio.vercel.app/support). To delete your Boseit account, see [account deletion](https://nightshiftgame.vercel.app/account-deletion).

## Credits and licences

Night Shift is made by Boseit Studio (Aarush). Third-party items, from the [software page](https://nightshiftgame.vercel.app/software):
- Sound effects by Kenney (kenney.nl), CC0.
- Character voices: Kokoro-82M by hexgrad, kokoro-js and Transformers.js (all Apache 2.0), running on ONNX Runtime (MIT). The voices are synthetic, not recordings of real people.
- Fonts: Oswald and VT323 (SIL Open Font License), Special Elite (Apache 2.0).
- Electron (MIT, with Chromium's licences), three.js (MIT) and supabase-js (MIT).
- eSpeak NG (GPL 3 or later) is inside the voice helper. The software page has the source links and a written offer for the source code.

Models, textures and the radio music are made in code by the game itself.

## Privacy

Without an account, your saves, settings and achievements stay on your computer. With a Boseit account, the game stores your email, username, display name, optional picture, cloud saves, settings and achievements. Character voices are generated on your computer, and what the characters say never leaves it. Read the [Night Shift privacy policy](https://nightshiftgame.vercel.app/privacy) and [terms](https://nightshiftgame.vercel.app/terms).

## Version history

<!-- sync:history:night-shift -->
| Version | Released | Release notes |
|---|---|---|
| 1.1.3 | 7 December 2026 | [What's new in 1.1.3](https://github.com/boseit-dev/boseit-builds/releases/tag/night-shift-1.1.3) |
| 1.1.2 | 7 December 2026 | [What's new in 1.1.2](https://github.com/boseit-dev/boseit-builds/releases/tag/night-shift-1.1.2) |
| 1.1.1 | 6 December 2026 | [What's new in 1.1.1](https://github.com/boseit-dev/boseit-builds/releases/tag/night-shift-1.1.1) |
| 1.1.0 | 1 December 2026 | [What's new in 1.1.0](https://github.com/boseit-dev/boseit-builds/releases/tag/night-shift-1.1.0) |
| 1.0.0 | 28 October 2026 | [What's new in 1.0.0](https://github.com/boseit-dev/boseit-builds/releases/tag/night-shift-1.0.0) |
<!-- /sync -->

Every release, with full notes and checksums, is on the [releases page](https://github.com/boseit-dev/boseit-builds/releases?q=night-shift).

## Security

Please report security problems privately, as described in the [security policy](https://github.com/boseit-dev/night-shift-game/security/policy). Don't post them in a public issue.

---

Night Shift © Boseit Studio. All rights reserved. Screenshots and clips are from the real game.
