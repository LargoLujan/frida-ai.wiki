# Troubleshooting

The interface is in Spanish, so the messages below are quoted as the app shows them, with an English explanation. A good first step for most problems is **Diagnóstico** (Diagnostics) in the account menu: it checks the AI provider, the triage provider, local embeddings, the Azure CLI session, the MCP servers and, in Graph mode, the Graph sign-in.

## The app does not start Teams

**Message:** `No se pudo iniciar WebView2 (¿runtime de Edge WebView2?)` ("WebView2 could not be started").

The embedded Teams client needs the Microsoft Edge WebView2 Runtime. The installer adds it; if you built from source, install the [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) and start the app again.

## Teams keeps asking to reconnect

Click **Reconectar** (Reconnect) in the toolbar. It clears the WebView2 disk cache, cache storage and service workers **without** signing you out, then reloads Teams. If it still fails, the app suggests trying **Reconectar** again or restarting the app. To start from a clean session, use the account menu to sign out of Teams, which clears the WebView2 data.

## Clicking "Sugerir respuesta" gives no suggestion

- **Triage decided no reply was needed.** The panel shows the explanation instead of a suggestion. Direct mentions of you always skip triage.
- **The provider failed.** The panel shows one of these messages:

| Message | Meaning | What to do |
|---|---|---|
| `⛔ CRÉDITOS DE API AGOTADOS (o problema de facturación)…` | Credits exhausted or a billing problem with the provider | Top up or fix billing in the provider's console. Local triage and drafting with Ollama still work |
| `⛔ Límite de peticiones de la API alcanzado…` | Rate limit or provider overloaded | Wait a few seconds and click the button again |
| `⛔ La clave de API no es válida o falta…` | Invalid or missing API key | Check it in **Configuración → IA & coste** |
| `⛔ Error del proveedor de IA: …` | Any other provider error | Read the message and run **Diagnóstico** |

- **The suggestion has low confidence (0.2).** The model's last message was not valid verdict JSON, so the raw text was shown as a low-confidence suggestion. The log records the first 500 characters of that output.

## The key error appears although the drafting key is correct

Triage errors are reported in the panel the same way as analysis errors. Only one API key is stored, for the drafting `Provider`. If triage uses a **different** cloud provider, set that provider's key in its environment variable (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY` or `GEMINI_API_KEY`), or use Ollama for triage. See [Configuration](Configuration#api-keys-and-environment-variables).

## Local features are unavailable

These messages mean Ollama or a local model is missing:

| Message | Feature |
|---|---|
| `Reescritura no disponible: instala Ollama ('ollama pull llama3.2:3b').` | Tone rewriting |
| `Búsqueda semántica no disponible: instala Ollama y ejecuta 'ollama pull nomic-embed-text'.` | Semantic search |
| `Modelo local no disponible (instala Ollama y 'ollama pull llama3.2:3b').` | Local memory rebuild |
| `ℹ RAG: embeddings locales no disponibles — se usará el conocimiento completo…` (Diagnostics) | RAG falls back to the full knowledge folder |

Install [Ollama](https://ollama.com) and pull the models:

```powershell
ollama pull llama3.2:3b
ollama pull nomic-embed-text
```

If you installed Ollama from the Frida.ai installer and the model download reported that Ollama was not yet on the `PATH`, open a new console and run the two commands above. If you changed the endpoint, check `OllamaBaseUrl` (default `http://127.0.0.1:11434`).

## Fabric or Azure lookups fail

**Message:** `No se pudo obtener token de Fabric desde la sesión del az CLI (¿está hecho 'az login'?)` ("could not get a Fabric token from the Azure CLI session"), or `❌ az CLI (ejecuta 'az login')` in Diagnostics.

The Fabric and Azure tools use your Azure CLI session. Run `az login` and try again. `fab` commands also need the Fabric CLI on the `PATH`.

## An MCP server does not work

A server that fails to connect is listed in **Diagnóstico** with `❌ MCP '<name>': ERROR: …` and does not stop the app. Check the `command` or `url` and the `env` values in the MCP configuration (**Configuración → Avanzado**). See [Configuration](Configuration#mcp-servers).

## Graph mode cannot list chats (403)

If your Azure CLI token lacks the `Chat.Read` permission, listing chats fails with a 403 and the app says: `Tu sesión de Azure CLI no tiene permiso para leer los chats de Teams (Chat.Read)…`. Use your own app registration (`AuthMode = app`) with the delegated `Chat.Read` permission. If you already use an app registration, the message asks you to check that `Chat.Read` is granted in Entra ID and sign in again.

Note that the chat-selection window is not opened from the current main window, so Graph mode is not fully wired; the embedded mode is the primary path.

## The agent does not see images

In embedded mode the Teams CDNs block cross-origin access to image pixels, so the agent receives only the alt text. Real images are sent to vision models only in Graph mode.

## A settings change has no effect

Settings apply after a restart. Save, and accept the restart the app offers.

## Windows shows "unknown publisher" or SmartScreen

The executables are not signed with a trusted certificate. Choose **More info → Run anyway**, or sign them with `sign/sign.ps1`; see [Installation](Installation#unknown-publisher-and-smartscreen-warnings).

## Reporting a problem

If none of this helps, open a [bug report](https://github.com/LargoLujan/frida-ai/issues/new/choose). Logs are in `%LOCALAPPDATA%\TeamsJarvis\logs`; they are not encrypted and contain chat and author names, so **remove chat content, names, keys and tokens before sharing them**.
