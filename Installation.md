# Installation

Frida.ai runs on **Windows 10 (version 1809 or later) or Windows 11, x64**, and needs the **Microsoft Edge WebView2 Runtime**. You can build a setup program with the installer scripts in the repository, or build and run the app from source.

Sources: [README, Getting Started](https://github.com/LargoLujan/frida-ai#getting-started) and [installer/README.md](https://github.com/LargoLujan/frida-ai/blob/main/installer/README.md) (Spanish).

## What you need

| Requirement | Needed for |
|---|---|
| Windows 10 1809+ or Windows 11, x64 | Always |
| Microsoft Edge WebView2 Runtime | Always (the installer adds it) |
| .NET 10 SDK | Building from source or publishing the installer |
| API key for Anthropic, OpenAI or Google Gemini | Cloud providers only; not needed for Ollama or Simulation |
| [Ollama](https://ollama.com) with `llama3.2:3b` and `nomic-embed-text` | Optional: free local triage, embeddings and RAG, summaries, tone rewriting |
| Azure CLI (`az login`) and Fabric CLI (`fab`) on the `PATH` | Optional: the Fabric and Azure tools |
| [Inno Setup 6+](https://jrsoftware.org/isinfo.php) (`iscc.exe` on the `PATH`) and PowerShell 7 | Building the installer |

Without Ollama the app still works: RAG falls back to the full knowledge folder, and tone rewriting, summaries and local memory rebuilds are unavailable.

## Option 1: build the installer

The installer is a single setup `.exe` that installs Frida.ai **per user**, without administrator rights.

1. Publish the app (self-contained `win-x64`, so .NET is not required on the target machine):

   ```powershell
   pwsh installer/publish.ps1
   ```

2. Download into `installer/redist/`:
   - `MicrosoftEdgeWebview2Setup.exe`, the [Evergreen Bootstrapper](https://developer.microsoft.com/microsoft-edge/webview2/) (always required);
   - `OllamaSetup.exe` from [ollama.com/download](https://ollama.com/download) (only if you want to bundle Ollama).

3. Compile the installer:

   ```powershell
   iscc installer/frida-setup.iss
   # -> installer/dist/Frida.ai-Setup-1.0.0.exe
   ```

### What the installer does

- Copies the app to `%LOCALAPPDATA%\Programs\Frida.ai`.
- Installs the WebView2 runtime silently.
- Optional tasks: desktop shortcut, start with Windows (the `TeamsJarvis` value under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`), and **install Ollama and the local models** (runs `ollama pull llama3.2:3b` and `ollama pull nomic-embed-text`).
- Offers to launch the app when it finishes.

Installing over a previous version keeps your data, because it lives in `%LOCALAPPDATA%\TeamsJarvis`.

### Unknown publisher and SmartScreen warnings

Unsigned executables can show an "unknown publisher" warning or a SmartScreen prompt. If SmartScreen warns the first time, choose **More info → Run anyway**, or sign the executable. `sign/sign.ps1` builds in Release, creates or reuses a self-signed code-signing certificate and signs `TeamsJarvis.exe`:

```powershell
pwsh ./sign/sign.ps1                    # build, create the certificate if needed, sign
pwsh ./sign/sign.ps1 -InstallToTrusted  # also trust the certificate on this machine (requires admin)
```

A self-signed certificate removes the "unknown publisher" warning only on machines where you install it as trusted; it does not remove SmartScreen warnings on other computers. [SIGNING.md](https://github.com/LargoLujan/frida-ai/blob/main/SIGNING.md) (Spanish) compares the options (self-signed, SignPath for open source, OV and EV certificates).

## Option 2: build and run from source

```powershell
git clone https://github.com/LargoLujan/frida-ai.git
cd frida-ai
dotnet build src/TeamsJarvis
dotnet run --project src/TeamsJarvis
```

To run the tests: `dotnet test tests/TeamsJarvis.Tests`. See [CONTRIBUTING.md](https://github.com/LargoLujan/frida-ai/blob/main/CONTRIBUTING.md) for the exact commands CI uses.

## First launch

1. Open **Configuración** (Settings) from the account menu (the avatar in the title bar).
2. In **IA & coste**, choose a provider and model and paste your API key. It is encrypted before being saved.
3. In **Perfil**, enter your name, role, reply language and any extra instructions.
4. If you use Ollama, set the triage provider to **Ollama (local)** in **Triaje & local**.
5. Save and let the app restart, sign in to Teams inside the app, open a chat and click **Sugerir respuesta** when you want a proposal.

To try the whole flow without an API key or any cost, choose the **Simulation** provider.

Next: [Configuration](Configuration).
