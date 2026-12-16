<p align="center">
  <img src="assets/banner.en.svg" alt="EWE Pop, your agent’s desktop companion" width="100%">
</p>

<p align="center">
  <a href="https://github.com/maximelebatardsartre/ework/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/Download-Windows-E600BF?style=for-the-badge&logo=windows&logoColor=white"></a>
  &nbsp;
  <a href="https://github.com/maximelebatardsartre/ework/releases/latest"><img alt="Download for macOS (beta)" src="https://img.shields.io/badge/Download-macOS%20(beta)-E600BF?style=for-the-badge&logo=apple&logoColor=white"></a>
</p>

<p align="center">
  <a href="https://github.com/maximelebatardsartre/ework/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/maximelebatardsartre/ework?style=flat-square&label=version&color=131D22"></a>
  <img alt="Free" src="https://img.shields.io/badge/price-free-82FFE4?style=flat-square">
  <img alt="No telemetry" src="https://img.shields.io/badge/telemetry-none-82FFE4?style=flat-square">
  <a href="LICENCE-UTILISATION.md"><img alt="Proprietary license" src="https://img.shields.io/badge/license-proprietary-131D22?style=flat-square"></a>
</p>

<p align="center"><a href="https://maximelebatardsartre.github.io/ework/en/"><b>See EWE Pop in motion on its website</b></a></p>

<p align="center"><a href="README.md">Français</a> · <b>English</b> · <a href="README.ar.md">العربية</a></p>

---

**EWE Pop** (formerly Ework) is a desktop companion for Windows and macOS (in beta). Pop is the face of your AI agent: you talk to him, give him missions and watch him work, without a terminal.

Pop is the heart of the EWE logo, drawn and animated entirely in code. He walks along the edges of your windows, jumps from one to the next, follows the time of day, reacts to the mouse, and steps out of the way as soon as an app goes full screen.

Got a Stream Deck? [**EWE Controller**](https://maximelebatardsartre.github.io/ewe-controller/en/), free, puts your agents and Pop on your keys. It works on its own, and links to EWE Pop with one press (Settings › Devices).

## Contents

- [What EWE Pop does](#what-ewe-pop-does)
- [Install EWE Pop](#install-ewe-pop)
- [Connect your agent](#connect-your-agent)
- [Updates](#updates)
- [Verify the downloaded file](#verify-the-downloaded-file)
- [Report a problem](#report-a-problem)
- [Privacy](#privacy)
- [License](#license)

## What EWE Pop does

| | |
| --- | --- |
| **He shows what the agent is doing** | Listening, thinking, writing, searching, reading, tidying, sending, analyzing, running, waiting… 84 animations, with anticipation, breathing, blinking and eyes that follow the mouse. |
| **A bubble above him** | Click Pop: you type a mission, the answer appears there, and one line says what the agent is doing. You approve or decline what it asks, and you can stop it. Shortcut: `Alt + Shift + Space`. |
| **A full window** | Seven sections: Chat, Activity, Missions, Files, Progress, Look, Settings. Conversations are kept on your computer. |
| **Your coding agents** | He launches Claude Code, Codex, Gemini CLI, Antigravity, GitHub Copilot or Cursor on your computer, and follows the ones working in your editors. If he cannot find one, he looks for it and checks that it responds. |
| **Talk to him** | Hold `Alt + Shift + V` or click the mic: Pop listens, and the text goes to the agent. Recognition runs on your computer (Whisper), in French, English and Arabic; the audio never leaves it. |
| **In three languages** | French, English and Arabic (right to left). He follows your computer’s language, or the one chosen in Settings. |
| **He looks like you** | Color, eyes, mouth, headwear, glasses, collar, glow, name: everyone makes their own. |
| **He lives alongside you** | A hello in the morning, coffee, lunch, yawns in the evening, sleep at night. He reacts to a copy, to a file you hand him, to music, to your return. |
| **He offers to help** | When help seems useful, a small card offers it. Nothing goes to the agent without your approval. Can be turned off. |
| **Low-key progress** | Optional and off by default: levels, ranks, badges, a card to share. No rankings between people. |
| **Discreet at work** | He hides in full screen, during quiet hours, when a chosen program is running, or for an hour on request. |

## Install EWE Pop

You need an agent: a [Hermes](https://github.com/NousResearch/hermes-agent) server (on your computer, your network or a server), a coding agent installed on the computer (Claude Code, Codex, Gemini CLI, Antigravity…), or simply an API key for a model (Claude, ChatGPT, Gemini, Mistral, OpenRouter, or a local model with Ollama or LM Studio).

| | Windows | macOS (beta) |
| --- | --- | --- |
| **System** | Windows 10 or 11, 64-bit | macOS 11 Big Sur or later, Apple Silicon or Intel |
| **File** | `EWE.Pop_x.y.z_x64-setup.exe` | `EWE.Pop_x.y.z_universal.dmg` |
| **Administrator rights** | No | No |

### On Windows

1. Open the [latest version](https://github.com/maximelebatardsartre/ework/releases/latest) and, under “Assets”, download **`EWE.Pop_x.y.z_x64-setup.exe`**.
2. Run it. It installs for your Windows account only.
3. Pop appears on the edge of your screen, and his icon next to the clock.

> [!NOTE]
> **“Windows protected your PC”**: the installer does not have a paid code-signing certificate. Click **More info**, then **Run anyway**. You can [verify the file](#verify-the-downloaded-file) first.

To uninstall: Settings › Apps › EWE Pop › Uninstall.

### On Mac (beta)

> [!IMPORTANT]
> **The Mac version is in beta.** It has every feature of the Windows version, but it has not yet been tried on enough Macs. If something goes wrong, report it from EWE Pop (**Settings › Report a problem**) or by email to contact@ewe.works, with a subject that starts with `[EWORK-BUG]`: include your macOS version and your type of Mac (Apple Silicon or Intel).

1. Open the [latest version](https://github.com/maximelebatardsartre/ework/releases/latest) and, under “Assets”, download **`EWE.Pop_x.y.z_universal.dmg`**.
2. Open it and drag **EWE Pop** into the **Applications** folder.
3. Launch EWE Pop from Applications. Pop appears on your screen, and his icon in the menu bar (not in the Dock).

> [!IMPORTANT]
> **First launch**: EWE Pop is not yet notarized by Apple, so macOS blocks it the first time (“EWE Pop cannot be opened…”). Click **OK**, then open **System Settings › Privacy & Security**, scroll down to the message about EWE Pop and click **Open Anyway**. Confirm with your password: you will not be asked again.
>
> If macOS says the app is “damaged”, it is the same protection: in Terminal, run `xattr -cr "/Applications/EWE Pop.app"`, then open EWE Pop as usual.

To uninstall: drag EWE Pop from Applications to the Trash.

#### macOS permissions

EWE Pop works without any permission: the character, the bubble, the agent, window edges, full screen. Three assistance options, off by default, need an approval that macOS asks you for the first time:

| EWE Pop option | macOS permission | What EWE Pop does with it |
| --- | --- | --- |
| Window titles | **Screen Recording** | Reads the **title** of the window in front. No image of the screen is taken. |
| Shortcut listening | **Input Monitoring** | Recognizes seven shortcuts (Cmd+C, V, X, Z, S, Cmd+Tab, screenshot). Any other key is ignored on the spot. |
| Reading a window | **Accessibility** | Reads the text of a window, only when you ask and for an allowed program. Never a password field. |

You grant or withdraw these permissions in **System Settings › Privacy & Security**. On Mac, EWE Pop knows that sound is playing, but not the title of the track.

## Connect your agent

1. Right-click Pop, **Connect an agent**.
2. Paste what you have, then **Connect**:
   - the agent’s address, in any form (`192.168.1.20`, `agent.example.com`, `https://…/v1`);
   - or a block that contains the address and the key (the lines of its `.env` file, for example).
3. No address or key at hand? **Ask my agent** copies an instruction to paste into your agent’s chat: it replies with a block to paste into EWE Pop.

For a coding agent or a model by API key: **Settings › Agents › Add an agent**, or **Models by API key**. If a coding agent does not connect, its card offers to look for it on the computer, choose its program, open its installation page or sign you in to it in a terminal.

The key is stored in the system keychain (Windows Credential Manager, macOS Keychain) and is never displayed. EWE Pop accepts HTTPS everywhere, and HTTP only to your computer or your private network.

<details>
<summary><b>Set up the agent by hand</b></summary>

On the agent’s machine, in `~/.hermes/.env`:

```
API_SERVER_ENABLED=true
API_SERVER_KEY=a-long-secret-key
```

Then run `hermes gateway`: the server listens on port 8642. For a remote server, use an SSH tunnel (`ssh -N -L 8642:127.0.0.1:8642 user@server`, then the address `http://127.0.0.1:8642`) or a reverse proxy over HTTPS.

</details>

## Updates

In Settings, you choose between **automatic** and **manual** updates. EWE Pop checks at launch, then every six hours, never in full screen. Every update is **signed**: EWE Pop checks the signature before installing it and refuses any update that does not carry it.

## Verify the downloaded file

The installers are built only by GitHub Actions, never on a personal computer. To check that your file is the one that was published:

1. Download `SHA256SUMS.txt` from the same version.
2. In the download folder:

   ```powershell
   # Windows, in PowerShell
   Get-FileHash .\EWE.Pop_x.y.z_x64-setup.exe
   ```

   ```bash
   # macOS, in Terminal
   shasum -a 256 EWE.Pop_x.y.z_universal.dmg
   ```

3. The hash shown must match the one listed for the file.

EWE Pop is published **only** on this page. An installer found anywhere else is not ours.

## Report a problem

In EWE Pop, **Settings › Report a problem** (or “Report a problem…” in the menu of the icon next to the clock): describe what is wrong and add your screenshots. EWE Pop prepares the email to contact@ewe.works, opens your mail app and the attachments folder. It sends nothing by itself.

Without EWE Pop at hand, write to contact@ewe.works with a subject in the form `[EWORK-BUG] v0.3.0 · Windows 11 · what is wrong`.

## Privacy

No account, no telemetry, no ads. EWE Pop only contacts the agent you specified, and this page for updates. What it observes on your computer stays there. Full details: [privacy page](CONFIDENTIALITE.md) (in French).

## License

EWE Pop is **free**, for personal and professional use alike. It is **not open source**: the source code is not published, and the app may not be resold, redistributed, modified or decompiled. Its use is governed by the [license agreement](LICENCE-UTILISATION.md) (in French). The French version of the license is the one that applies.

EWE Pop, its character and its animations © 2026 eSpri Studio. All rights reserved. The EWE name and logo belong to EWE.

<p align="center">
  <sub>Developed by <b>eSpri Studio</b> · A custom agent for your business? <a href="https://ewe.works">ewe.works</a></sub>
</p>
