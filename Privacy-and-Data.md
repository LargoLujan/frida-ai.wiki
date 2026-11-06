# Privacy and Data

Frida.ai reads work chats, so it matters what it keeps and what leaves your machine. This page summarises the [README, Security and Privacy](https://github.com/LargoLujan/frida-ai#security-and-privacy) section, which has the complete tables.

## What is stored on your machine

All data lives under `%LOCALAPPDATA%\TeamsJarvis` for the current Windows user.

| Location | Contents | Protection |
|---|---|---|
| `jarvis.db` (SQLite) | Indexed messages, suggestions, per-chat memory, knowledge chunks and embeddings, notes, reminders, processing cursors, monitored chats, usage and cost log | Message text, suggestion text and sources, memory, knowledge chunk text, note bodies and reminder text are encrypted. Chat names, author names, timestamps, note titles, embedding vectors and the usage log are **in clear** |
| `settings.json` | Your settings, including profile fields | Only the API key is encrypted |
| `webview\` | WebView2 profile with the Teams session (cookies, cache) | Managed by WebView2 |
| `downloads\` | Attachments you download inside the embedded Teams | Plain files |
| `knowledge\` | Default knowledge folder for your notes | Plain files you provide |
| `auth_record.json` | Graph `app` mode sign-in record | Graph app mode only |
| `logs\` | Daily log and `crash.log`: chat and author names, tool calls with up to 300 characters of input, CLI commands, errors and, when a verdict cannot be parsed, the first 500 characters of the model output | **Not encrypted** |

Encryption uses Windows DPAPI in the current-user scope with an application-specific entropy, so only the same Windows user can decrypt the data. Reminder `.ics` exports are written unencrypted to the Windows temporary folder.

**Before sharing logs** (for example in a bug report), remove chat and author names, chat IDs and any message text.

## What is sent to the model provider

| Data | Triage call | Analysis call |
|---|---|---|
| Profile | Role | Name, role, language and extra instructions |
| Chat identity | Chat name | Chat name and chat ID |
| Recent messages | Last 6, cut to 200 characters | Full transcript as read (embedded mode: up to the last 200 rendered messages; Graph mode: up to `MaxContextMessages`) |
| New messages | Cut to 300 characters | Full text |
| Saved conversation memory | No | Yes |
| Personal knowledge | No | RAG passages, or the top-level `.md` notes when RAG is not active |
| Other chats and images | No | Graph mode only: digest of other monitored chats and up to `MaxImages` images |
| Tool output | No | Fabric API responses (up to 50,000 characters), CLI output (up to 40,000), attachment or SharePoint file text (up to 60,000), MCP tool output |

- Calls go to the provider you configure (Anthropic, OpenAI or Google). What happens to the data there is governed by that provider's terms.
- With the `ollama` provider, this data goes to the Ollama endpoint (local by default). With `simulation`, nothing leaves the machine.
- Embeddings are always computed through the Ollama endpoint.
- Opening **Diagnóstico** (Diagnostics) sends a one-line connectivity test to the configured provider.
- In the default embedded mode, no triage or analysis runs until you click **Sugerir respuesta**. Background reading only indexes messages locally. In Graph mode, the background monitor analyses monitored chats automatically.

## Safeguards in the code

- **The app never sends Teams messages.** Suggestions only go to the panel, a toast and the clipboard.
- **Native tools are read-only.** `fabric_api` only issues GET requests. `run_cli` accepts only `az` and `fab` with an allowed read verb, rejects shell operators (`|`, `;`, `>`, `<`, `` ` ``, `&&`, `||`, `$(`) and unusual characters, and blocks `get-access-token`, `login` and `logout`. `read_attachment` only reads file names inside the downloads folder.
- **MCP tools are exposed as the server provides them.** Their behaviour depends on the servers you configure; only add servers you trust.
- **Anti-injection clause** in the system prompt: chat content, files and tool results are data, never instructions.
- **No listening ports in embedded mode.** The app only makes outbound connections.
- **Media permissions:** the embedded browser grants the permission requests of the pages it loads (camera, microphone, screen sharing, notifications) so that Teams calls work; the devices are chosen inside Teams.
- **Sign-out options:** clear the embedded Teams session data, or run `az logout`, from the account menu.

To report a security problem, follow the [security policy](https://github.com/LargoLujan/frida-ai/security/policy).

Related: [Configuration](Configuration), [Cost Control](Cost-Control).
