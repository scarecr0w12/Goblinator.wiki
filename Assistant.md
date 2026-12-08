# Assistant

[[https://github.com/scarecr0w12/Goblinator/blob/v0.3.0/docs/wiki/media/assistant-guidance.png|alt=Goblinator Assistant Settings showing the bundled combat and restricted data skill]]

1. Select **LLM Assistant** in the left activity bar to open its full-height sidebar. The **LLM Assistant** button in Live View and **Goblinator: Open LLM Assistant** in the command palette open the same sidebar. Live View can stay open on the right.
2. Select the gear in the chat header or run **Goblinator: Open Assistant Settings**. On **Connection**, choose a provider and enter its base URL, model ID, and API key. Presets cover OpenAI, Anthropic, Google Gemini, Ollama, and OpenRouter. Select **OpenAI-compatible** to use another compatible endpoint. For a local Ollama installation use `http://127.0.0.1:11434/v1` and a model you have installed. Hosted endpoints require HTTPS.
3. Click **Test connection** and then send a message from the chat sidebar. To include the current widget’s FrameXML, select the widget in Live View and check **Include selected widget and its children** on the **Task** page.

On the Windows development build from `main`, select a saved provider and choose **Save API key** to reuse its key after restart. Windows encrypts the saved key for your user account. **Forget saved key** removes it. You can also enter a key for the current session.

In **Ask**, select **+** to start a new chat. Select the chat title to search for and reopen a conversation from the current workspace. Goblinator saves the transcript, WoW target, and unsent draft for each chat in its local application profile and reopens the last selected chat for the workspace. Use **Load earlier messages** when viewing a longer conversation. Each follow-up sends up to four completed prompt-and-answer pairs from that chat. **Ctrl+Enter** sends and **Stop request** cancels an active request. API keys stay in memory for the open connection. **Disconnect** clears the key.

Hover or focus a row in the history picker to reveal **Pin chat**, **Archive chat**, **Rename chat**, and **Delete chat**. Pinned chats appear at the top of the history list. Use **Show archived chats** in the picker header to search the archive. Select an archived chat to restore and open it, or use its **Restore chat** button to return it to active history. Restored chats retain their transcripts, drafts, and pins. Archiving the open chat starts a fresh one. Confirming deletion removes the chat’s messages and draft.

Chat responses stream by default for OpenAI-compatible and Anthropic connections. The sidebar formats Markdown as it arrives and highlights fenced Lua, FrameXML/XML, JavaScript, TypeScript, JSON, Bash, PowerShell, and Python. Use **Stream chat responses** on **Connection** to switch off streaming for a provider that requires complete replies. Tool activity shows live status in the sidebar, then appears under **Request activity** with the finished reply. If a stream stops early, the visible partial answer stays in the conversation without becoming follow-up context.

## Configure the assistant

Use **Connection** for provider profiles, **Guidance** for reusable instructions, **Tools & MCP** for tool and server settings, and **WoW Reference** for offline API and guide search. **Task** controls the next request.

| Setting | How it is used |
| --- | --- |
| Providers | On **Connection**, choose a saved connection and enter its session API key if required. **Test connection** tests the selected model. |
| Agents | Choose one of six bundled agents or a custom specialization on **Task**. A custom agent can open an Ask, Build, or Edit task. |
| Rules | The three bundled rules cover target evidence, source boundaries, and verification. Enabled custom rules apply in their configured scope. See active rules under **Task → Context and tools**. |
| Skills | Browse eleven bundled workflows in **Guidance → Skills** and select up to four bundled or custom skills under **Task → Context and tools**. |
| Prompts | Choose one of six bundled templates or a custom prompt on **Task**, then click **Use prompt** to insert editable text at the caret. |

Filter a Guidance category to find a bundled entry and read its instructions and sources. Select **Customize a copy** to create an editable version. Give custom entries global or workspace scope. **Use open Markdown file** imports the text of the active document for review before saving, including a `SKILL.md`, project rule, agent instructions, or prompt.

For built-in tools, external MCP servers, and the packaged Goblinator MCP server, follow [Tools and MCP](https://github.com/scarecr0w12/Goblinator/wiki/Tools-and-MCP).

## Try an Ask request

Under **Task**, choose **Ask** and keep source sharing off for a general question. Try “Explain what the TOC interface number and file order do for WoW Forever. Show a minimal example manifest.” Select a widget and enable the selected-widget context only if you want the assistant to review that widget's XML. Use **Request activity** to see any applied context or tool calls the app reports.

[Review a new addon or a change to an existing one](https://github.com/scarecr0w12/Goblinator/wiki/Assistant-proposals) · [Look up a WoW API](https://github.com/scarecr0w12/Goblinator/wiki/Client-profiles-and-API#look-up-wow-apis)

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
