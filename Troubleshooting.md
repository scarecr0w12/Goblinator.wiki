# Troubleshooting

| Symptom | What to check |
| --- | --- |
| The preview picked the wrong TOC | Expand **Addon project** and select **WoW target**. Confirm the manifest belongs to the addon folder and declares the expected interface. |
| A frame cannot be moved | Design movement requires positive literal dimensions and one supported literal anchor. Open the source to edit inherited, relative, external, or multi-anchor layouts. |
| The Lua view has no windows | Check **Lua output** for startup errors. Try the addon's slash command, and open the parent workspace if the addon has required siblings. |
| API lookup has no exact symbol match | Check the target and spelling in **WoW Reference**, then inspect the pinned source linked from **Bundled build coverage**. |
| A model request fails | Run **Test connection** and verify the base URL, model ID, and session key. Try disabling streaming if the endpoint requires complete replies. |
| An external MCP tool is missing | In **Tools & MCP**, inspect the saved server, select the tool, and save. In **Task → Context and tools**, select the server and allow its listed tools for the next request. |
| The packaged MCP server fails to start | Use the full paths for the installed executable and script inside `app.asar`. Set `ELECTRON_RUN_AS_NODE` to `1` in the client configuration. [Packaged MCP setup](https://github.com/scarecr0w12/Goblinator/wiki/Tools-and-MCP#connect-another-mcp-client) |
| An edit proposal has gone stale | Refresh the file selection and generate a fresh proposal with the current source. |

Source-level edits and approved existing-addon changes follow the editor's Save and Auto Save settings. Preview interactions use simulated state. Verify game-sensitive behavior in the intended WoW client using your own test workflow.

## Get help

If the installer fails to open, confirm that you downloaded the `x64.exe` release asset to a Windows x64 machine and compare its SHA-256 digest with the published checksum. Build and packaging errors usually need the Node.js version, Python version, and the failing command from the [build guide](https://github.com/scarecr0w12/Goblinator/blob/main/docs/build-and-release.md).

For a workflow question, describe what you tried in [Q&A](https://github.com/scarecr0w12/Goblinator/discussions/categories/q-a). For a reproducible problem, open a [bug report](https://github.com/scarecr0w12/Goblinator/issues/new/choose) with the Goblinator version, client target, and a shareable reproduction. Include the exact Lua output or a screenshot when it helps explain the result.

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
