# Assistant

[[https://github.com/scarecr0w12/Goblinator/blob/main/docs/wiki/media/assistant-settings.png|alt=Full-screen app showing Assistant Settings in the editor beside chat and Live View]]

1. Select **LLM Assistant** in the left activity bar to open its full-height sidebar. The **LLM Assistant** button in Live View and **Goblinator: Open LLM Assistant** in the command palette open the same sidebar. Live View can stay open on the right.
2. Select the gear in the chat header or run **Goblinator: Open Assistant Settings**. On **Connection**, choose a provider and enter its base URL, model ID, and API key. Presets cover OpenAI, Anthropic, Google Gemini, Ollama, and OpenRouter. Select **OpenAI-compatible** to use another compatible endpoint. For a local Ollama installation use `http://127.0.0.1:11434/v1` and a model you have installed. Hosted endpoints require HTTPS.
3. Click **Test connection** and then send a message from the chat sidebar. To include the current widget’s FrameXML, select the widget in Live View and check **Include selected widget and its children** on the **Task** page.

In **Ask**, select **+** to start a new chat. Select the chat title to search for and reopen a conversation from the current workspace. Goblinator saves the transcript, WoW target, and unsent draft for each chat in its local application profile and reopens the last selected chat for the workspace. Use **Load earlier messages** when viewing a longer conversation. Each follow-up sends up to four completed prompt-and-answer pairs from that chat. **Ctrl+Enter** sends and **Stop request** cancels an active request. API keys stay in memory for the open connection. **Disconnect** clears the key.

Hover or focus a row in the history picker to reveal **Pin chat**, **Archive chat**, **Rename chat**, and **Delete chat**. Pinned chats appear at the top of the history list. Use **Show archived chats** in the picker header to search the archive. Select an archived chat to restore and open it, or use its **Restore chat** button to return it to active history. Restored chats retain their transcripts, drafts, and pins. Archiving the open chat starts a fresh one. Confirming deletion removes the chat’s messages and draft.

Chat responses stream by default for OpenAI-compatible and Anthropic connections. The sidebar formats Markdown as it arrives and highlights fenced Lua, FrameXML/XML, JavaScript, TypeScript, JSON, Bash, PowerShell, and Python. Use **Stream chat responses** on **Connection** to switch off streaming for a provider that requires complete replies. Tool activity shows live status in the sidebar, then appears under **Request activity** with the finished reply. If a stream stops early, the visible partial answer stays in the conversation without becoming follow-up context.

## Configure the assistant

Open **Assistant Settings → Library**, choose a category, and save a new setting or select an existing one to edit it. Settings are stored in the Goblinator user profile. Provider profiles save endpoint and model information. Agents, rules, skills, and prompt templates can apply to all workspaces or one selected workspace. Use **Use open Markdown file** to load text from the active editor for review before saving, including an existing `SKILL.md`, project rule, agent instructions, or saved prompt.

| Setting | How it is used |
| --- | --- |
| Providers | On **Connection**, choose a saved connection and enter its session API key if required. **Test connection** tests the selected model. |
| Agents | On **Task**, choose a built-in or custom specialization in **Agent**. A custom agent can open a designated Ask, Build, or Edit mode and supply task guidance. |
| Rules | Enabled rules apply in their configured scope. See active rules in **Task → Context and tools**. |
| Skills | Select up to four saved Markdown skills in **Task → Context and tools**. |
| Prompts | On **Task**, select a prompt template and click **Use prompt** to insert it at the caret. Edit the text before sending. |
| MCP servers | Save a Streamable HTTP URL or an absolute local executable path and arguments. **Inspect saved server** lists its tools. Select individual names and save the allowed list. |

To use MCP for a request, select the server in **Task → Context and tools**, enter a token if needed, and check **Allow this server’s listed tools for the next request**. You can also independently enable **WoW API tool calls** for a model that supports function calling. **Request activity** shows applied guidance and tool calls. Tools receive model-supplied arguments, so approve servers and tools appropriate to the task. Keep API keys and MCP tokens in the session fields. A local stdio server runs as a separate process under your desktop account.

## Try an Ask request

Under **Task**, choose **Ask** and keep source sharing off for a general question. Try “Explain what the TOC interface number and file order do for WoW Forever. Show a minimal example manifest.” Select a widget and enable the selected-widget context only if you want the assistant to review that widget's XML. Use **Request activity** to see any applied context or tool calls the app reports.

[Review a new addon or a change to an existing one](https://github.com/scarecr0w12/Goblinator/wiki/Assistant-proposals) · [Look up a WoW API](https://github.com/scarecr0w12/Goblinator/wiki/Client-profiles-and-API#look-up-wow-apis)

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
