<div align="center">

# SMARAN.AI — Official Downloads

**Your Free, Private, Local-First AI Assistant for Windows, Android, Linux & VS Code**

[**Official Website & Downloads**](https://smaran-ai-os.vercel.app/) · [**Documentation**](https://smaran-ai-os.vercel.app/docs.html) · [**Feature Showcase**](https://smaran-ai-os.vercel.app/showcase.html) · [**VS Code Extension (`v2.35.1`)**](https://marketplace.visualstudio.com/items?itemName=ShashwatMishra.smaran-ai-codex)

</div>

---

## Download `v1.1.100`

| Platform | Download | Notes |
| --- | --- | --- |
| **Windows 10 & 11 (64-bit)** | [**Get from Microsoft Store**](https://apps.microsoft.com/detail/9P5GW587VP6G) · [`SMARAN.AI-Setup.exe`](https://github.com/SHASHWAT-MISHRA-997/SMARAN.AI-downloads/releases/download/v1.1.100/SMARAN.AI-Setup.exe) | The Store copy is signed by Microsoft (passes SmartScreen & Smart App Control) and updates itself. |
| **Android 7.0+** | [`SMARAN-AI.apk`](https://github.com/SHASHWAT-MISHRA-997/SMARAN.AI-downloads/releases/download/v1.1.100/SMARAN-AI.apk) | Works on its own (a downloaded phone model works with the internet off, or use your own Gemini/Groq/OpenRouter key) and pairs with your PC. |
| **Linux x86-64** | [**Get from Snap Store**](https://snapcraft.io/smaran-ai) (`sudo snap install smaran-ai`) · [`.deb`](https://github.com/SHASHWAT-MISHRA-997/SMARAN.AI-downloads/releases/download/v1.1.100/smaran-ai_1.1.100_amd64.deb) · [`.rpm`](https://github.com/SHASHWAT-MISHRA-997/SMARAN.AI-downloads/releases/download/v1.1.100/smaran-ai-1.1.100-1.x86_64.rpm) · [`.AppImage`](https://github.com/SHASHWAT-MISHRA-997/SMARAN.AI-downloads/releases/download/v1.1.100/SMARAN.AI-1.1.100-x86_64.AppImage) · [`.tar.gz`](https://github.com/SHASHWAT-MISHRA-997/SMARAN.AI-downloads/releases/download/v1.1.100/smaran-ai-linux-glibc239-x86_64.tar.gz) | Snap runs on any distribution with snapd and updates itself. Direct packages need glibc 2.38 or newer (Ubuntu 24.04, Debian 13, Fedora 39, Mint 22 and newer). |
| **VS Code Extension** | [**SMARAN.AI Codex (`v2.35.1`)**](https://marketplace.visualstudio.com/items?itemName=ShashwatMishra.smaran-ai-codex) | Coding agent in VS Code with a built-in Browser tab for testing local web apps. |
| **Command line (`smaran`)** | [`smaran.exe`](https://github.com/SHASHWAT-MISHRA-997/SMARAN.AI-downloads/releases/download/v1.1.100/smaran.exe) · [`smaran-linux-x86_64`](https://github.com/SHASHWAT-MISHRA-997/SMARAN.AI-downloads/releases/download/v1.1.100/smaran-linux-x86_64) | Single-file terminal client that talks to the running desktop app. |

---

## What's new (updated 17 December 2026)

- **Works in airplane mode (phone)**: with Gemma 4 downloaded, the phone hears voice calls and dictation itself when speech recognition needs the internet. Photo Analysis, Live Vision and the Meeting Transcriber run on the phone model; voiceovers save as WAV in the phone's own voices, Hindi included; Research writes offline; Fetch & Save keeps a search until you are back online.
- **Characters hand over the task**: "Jarvis, move to Ultron" or "Ultron, Venom ko bulao" moves the call with the unfinished task and what was said; every character remembers your calls with the others. Maya and Myra speak warmly, Jarvis like a friend.
- Builds: Android 21278, Microsoft Store 1.1.108.0 (app version stays 1.1.100).


- **Works with the internet off (phone)**: agents and the Office Suite AI run on the model downloaded to the phone. Slides, docs and sheets get tables, pie and bar charts, flowcharts, timelines and pseudo code; sheets use real formulas. The Web chip hides when you are offline.
- **Docs and Sheets fit a phone**: the ribbon scrolls, export opens as a bottom sheet, and sheet cells no longer cut text.
- **Voice characters by name**: Jarvis (British AI butler), Maya, Myra, Ultron (smooth and theatrical) and Venom (deep, growling double voice), each with its own voice and world. "Hey Jarvis", "Hey Maya", "Hey Myra", "Hey Ultron" or "Hey Venom" opens that character, and characters hand the call to each other ("Myra, Maya ko bulao").
- **Set up local AI**: SMARAN installs Ollama by itself on Windows, Linux and macOS when the PC does not have it.
- **Plugins and connectors**: real connectors for Google Workspace, hosting and GitHub, or make one from a prompt; the Code agent tests its own pages in the built-in browser.
- **Fixes**: a tab left open across an update reloads instead of erroring; no more session-refresh bursts; security fixes for model-folder paths, eSpeak file reads and SheetJS 0.20.3.
- **Continue anywhere**: link your PC to your own SMARAN server (any VPS, private over Tailscale); chats, Code runs, memory, notes and docs sync both ways.
- **@ mentions and / actions do real work**: `/plan`, `/goal`, `/research`, `/team`, `@plugin` and `@mcp`.

Full release notes: [v1.1.100](https://github.com/SHASHWAT-MISHRA-997/SMARAN.AI-downloads/releases/tag/v1.1.100).
