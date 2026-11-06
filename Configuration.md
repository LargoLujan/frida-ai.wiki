# Configuration

Most settings are edited in the **Configuración** (Settings) window, opened from the account menu. They are saved to `%LOCALAPPDATA%\TeamsJarvis\settings.json`, which is layered on top of `src/TeamsJarvis/appsettings.json` at start-up. Both files use a `Jarvis` section. **Changes apply after a restart**; the app offers to restart when you save.

The full settings reference, with defaults and the tab where each one is edited, is in the [README, Configuration](https://github.com/LargoLujan/frida-ai#configuration). This page covers the settings you are most likely to change.

## Settings tabs

| Tab | What you set there |
|---|---|
| **Teams** | Source mode (`browser` = embedded Teams, `graph` = Microsoft Graph) and, for Graph mode, the sign-in method and tenant or client ID |
| **IA & coste** | Provider, model, effort and API key |
| **Triaje & local** | Triage on or off, triage provider, Ollama URL, embedding model, RAG and conversation indexing |
| **Perfil** | Your name, role, reply language and extra instructions |
| **Sistema** | Graph-mode context limits and start with Windows |
| **Avanzado** | Knowledge folder, `az` and `fab` CLI access, MCP servers |

## Key settings

| Setting | Default | Notes |
|---|---|---|
| `SourceMode` | `browser` | `browser` = embedded Teams (WebView2); `graph` = Microsoft Graph |
| `Provider` | `claude` | `claude`, `openai`, `gemini`, `ollama` or `simulation` |
| `Model` | `claude-opus-4-8` | Drafting model; the list changes with the provider and free text is accepted |
| `Effort` | `high` | `low`, `medium`, `high` or `max`; used by the Claude agent |
| `TriageEnabled` | `true` | Run the cheap triage before the full analysis |
| `TriageProvider` | empty (same as `Provider`) | For example `ollama` for free local triage |
| `TriageModel` | empty (provider default) | `settings.json` only. Defaults: `claude-haiku-4-5`, `gpt-4o-mini`, `gemini-2.0-flash`, `llama3.2:3b` |
| `OllamaBaseUrl` | `http://127.0.0.1:11434` | Ollama endpoint for local triage, drafting, embeddings and local tasks |
| `RagEnabled` | `true` | Inject only relevant knowledge passages instead of the whole folder |
| `RagTopK` | `5` | `settings.json` only. Passages injected per analysis |
| `KnowledgeDir` | empty (`%LOCALAPPDATA%\TeamsJarvis\knowledge`) | Folder with your `.md` and `.txt` notes |
| `Profile.Name` | empty | Used in the prompt and for mention detection |
| `Profile.Language` | `es` | Reply language, `es` or `en` |
| `MaxToolIterations` | `15` | `settings.json` only. Maximum tool-loop rounds per analysis |
| `HistoryRounds` | `3` | `settings.json` only. Scroll-up rounds when **Histórico** is ticked |

## API keys and environment variables

The API key you paste in **IA & coste** is stored DPAPI-encrypted in `settings.json` (`ApiKeyProtected`, with an `enc:v1:` prefix). Leave the field empty to keep the current key.

| Variable | Read by | Notes |
|---|---|---|
| `ANTHROPIC_API_KEY` | Anthropic SDK (`ClaudeAgent`) | Default when the provider is `claude` |
| `OPENAI_API_KEY` | `OpenAiAgent` | Used when the provider is `openai` |
| `GEMINI_API_KEY` | `GeminiAgent` | Used when the provider is `gemini` |

At start-up the app decrypts the stored key and sets the variable that matches `Provider`, for the app process only. **Only one key is stored**, so if the triage provider is a different cloud provider, set that provider's key in its environment variable yourself.

## CLI tools

The agent's `run_cli` tool runs `az` and `fab` commands that pass `CliCommandValidator`:

| Setting | Default | Notes |
|---|---|---|
| `Cli.Az` | enabled, verbs `list`, `show` | Enable or disable in the Advanced tab; edit verbs in `settings.json` |
| `Cli.Fab` | enabled, verbs `ls`, `get`, `exists`, `desc`, `api` | Enable or disable in the Advanced tab; edit verbs in `settings.json` |

Shell operators are rejected, and `get-access-token`, `login` and `logout` are blocked. Commands time out after 90 seconds. The Fabric and Azure tools use your `az login` session.

## MCP servers

Paste MCP server configuration in the **Avanzado** tab. The standard format used by other MCP clients works (a bare map or the internal array format also work). Use `url` instead of `command` for HTTP servers:

```json
{
  "mcpServers": {
    "azure": {
      "command": "npx",
      "args": ["-y", "@azure/mcp@latest", "server", "start"],
      "env": {}
    },
    "my-http-server": {
      "url": "https://example.com/mcp"
    }
  }
}
```

- stdio and HTTP servers are supported.
- Each server's tools are offered to the agent as `mcp_<server>_<tool>`.
- A server that fails to connect is reported in **Diagnóstico** (Diagnostics) and does not stop the app.
- MCP tools are exposed as each server provides them, so they are not limited to read-only operations. **Only add servers you trust.**

## Graph mode settings

These apply only when `SourceMode` is `graph`:

| Setting | Default | Notes |
|---|---|---|
| `AuthMode` | `azcli` | `azcli` reuses `az login`; `app` uses your own Entra ID app registration |
| `TenantId` / `ClientId` | empty | Required for `app` mode |
| `MaxContextMessages` | `30` | Messages fetched per analysis |
| `MaxImages` | `5` | Maximum images sent per analysis |
| `PollSeconds` | `20` | Polling interval (minimum 5) |
| `DebounceSeconds` | `10` | Wait after the newest message |

In `app` mode the delegated read-only scopes are `Chat.Read`, `User.Read`, `Sites.Read.All` and `Files.Read.All`. If the Azure CLI token lacks `Chat.Read`, listing chats fails with a 403 and you need an app registration.

Related: [Privacy and Data](Privacy-and-Data), [Cost Control](Cost-Control).
