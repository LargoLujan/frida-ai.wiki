# Frida.ai

Frida.ai is a Windows desktop app that embeds Microsoft Teams and adds an assistant panel next to it. When you ask for it, it reads the chat you have open, checks the facts with read-only tools and proposes a reply that cites its sources. You review the reply, copy it and paste it into Teams yourself: **Frida.ai never sends anything for you.**

It is an open-source personal project (MIT License) at version 1.0.0. The user interface, prompts and installer are in Spanish.

## How it works

1. **Teams runs inside the app.** The Teams web client is hosted in WebView2. A small script injected into the page reads the open chat from the page and passes it to the app. No Microsoft Graph access, app registration or listening port is needed in this default mode.
2. **Background reading is free.** With **Auto-leer** on, messages are only indexed in a local, encrypted store for search. No AI model is called.
3. **You click "Sugerir respuesta".** The app collects the conversation, the chat's saved memory and relevant passages from your notes folder (local RAG with Ollama, if available).
4. **Triage first.** Unless a new message mentions you, a cheap or local model decides whether a reply is needed. If not, the panel explains why.
5. **Agent analysis.** The configured model (Claude, OpenAI, Gemini or local Ollama) investigates with read-only tools (Microsoft Fabric API, allowlisted `az` and `fab` commands, downloaded attachments) and any MCP servers you configure, then returns a suggested reply with a confidence level and sources.
6. **You decide.** The suggestion appears in the panel (and as a Windows toast if the window is in the background). You copy it into Teams.

An optional **Microsoft Graph mode** reads chats through the Graph API instead and analyses monitored chats in the background. The embedded mode is the primary, fully wired path.

## Pages

- [Installation](Installation): build the installer or run from source, and first launch.
- [Configuration](Configuration): settings, environment variables and MCP servers.
- [Privacy and Data](Privacy-and-Data): what is stored, what is sent to the model provider, and the safeguards.
- [Cost Control](Cost-Control): how API spend is kept low and visible, with simulated monthly estimates.
- [Troubleshooting](Troubleshooting): common problems and the messages the app shows.

## Links

- [README](https://github.com/LargoLujan/frida-ai#readme): full description, architecture and settings reference.
- [Known limitations](https://github.com/LargoLujan/frida-ai#known-limitations)
- [Releases](https://github.com/LargoLujan/frida-ai/releases)
- [Contributing](https://github.com/LargoLujan/frida-ai/blob/main/CONTRIBUTING.md) and [Security policy](https://github.com/LargoLujan/frida-ai/security/policy)

## Roadmap board

The open work is tracked as issues on the public [Frida.ai roadmap](https://github.com/users/LargoLujan/projects/3) board, grouped by status: Backlog, Planned, In progress and Done. No dates are promised.
