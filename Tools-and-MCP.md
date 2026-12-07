# Tools and MCP

## Use Goblinator's built-in tools

1. Open **Assistant Settings → Task → Context and tools** and expand **Built-in tools for the next request**.
2. Choose specific tools or select **Select WoW Reference tools** to enable the five offline reference tools together. Use a provider and model that supports function calling.
3. Send your request and inspect **Request activity** to see which tools ran.

The desktop has ten built-in tools. Five inspect WoW client profiles, API declarations, cross-build differences, UI references, or development guides. The other five inspect the shared manifest or selected Lua and FrameXML, validate source, summarize simulated startup, and plan a package inventory. Source excerpts and simulated startup require the files you select in **Edit**. [Tool inventory and data boundaries](https://github.com/scarecr0w12/Goblinator/blob/v0.3.0/docs/assistant-research.md#what-ships)

## Use an external MCP server in Goblinator

1. In **Tools & MCP**, choose **New setting**. Enter a Streamable HTTP URL or an absolute local executable path with one argument per line. Save the setting.
2. Choose **Inspect saved server**. Select the tool names you want the model to use and save the list.
3. In **Task → Context and tools**, select the server, enter a session token if needed, and enable **Allow this server’s listed tools for the next request**.
4. Send the request and review **Request activity**. Use separate requests for project tools and external servers.

[[https://github.com/scarecr0w12/Goblinator/blob/v0.3.0/docs/wiki/media/mcp-tool-activity.png|alt=Goblinator Task settings showing the selected fixture MCP server and a completed call in the chat sidebar]]

A stdio command runs under your Windows account. Choose a server you trust and review the access its tools require. Provider keys and MCP tokens belong in their session fields.

## Connect another MCP client

Goblinator 0.3.0 ships a stdio server for the five read-only WoW reference tools. Configure the MCP client to launch the installed executable with `ELECTRON_RUN_AS_NODE=1` and the full path to the script inside `app.asar`. Adjust both example paths to point to your installation. For clients that use the `mcpServers` format, the entry looks like this.

```json
{
  "mcpServers": {
    "goblinator-wow-reference": {
      "command": "C:/Users/YourName/AppData/Local/Programs/Goblinator/Goblinator.exe",
      "args": ["C:/Users/YourName/AppData/Local/Programs/Goblinator/resources/app.asar/preview/wow-mcp-server.cjs"],
      "env": { "ELECTRON_RUN_AS_NODE": "1" }
    }
  }
}
```

List tools to confirm the connection. Call `wow_target_profiles` with `{}` to list the builds, or call `wow_api_lookup` with `{ "targetId": "forever", "query": "ADDON_LOADED" }` for a pinned declaration. Build-bound calls accept `forever`, `retail`, `mists`, `era`, or `anniversary`. The tools use bundled catalogs and need no API token or WoW installation.

[Assistant](https://github.com/scarecr0w12/Goblinator/wiki/Assistant) · [Clients and API reference](https://github.com/scarecr0w12/Goblinator/wiki/Client-profiles-and-API) · [Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
