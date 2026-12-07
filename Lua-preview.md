# Lua preview

[[https://github.com/scarecr0w12/Goblinator/blob/main/docs/wiki/media/lua-preview.png|alt=Full-screen Lua simulator showing a button, a tap counter, and callback output]]

Open a Lua, FrameXML, or TOC file and click **Run Lua preview** in Live View. The simulator uses the selected target’s TOC and current editor buffers. With an individual Lua file open, it can also run that file directly. In **Addon Proposal**, the same button runs the reviewed changes in memory over the addon sources.

Choose **Guild officer** from **Simulated character** for UI that needs guild privileges. Enter an addon's slash command in the preview command box and click **Run** to open a window it creates on demand. Click buttons, type into inputs, or change supported sliders to test the addon's Lua callbacks. **Lua output** displays `print()` messages and callback errors. **Reset simulation** reloads the source with fresh state. **Back to design** returns to the static canvas.

To preview an addon with required siblings, open the parent folder that contains the addon copies, then open the dependent addon's TOC. Live View renders supported addon-owned BLP and TGA textures, TTF and OTF fonts, and Lua widget styles. Its game state and startup timers are simulated. SavedVariables, Blizzard assets, and the full client API are outside the simulator's current coverage.

## Read the results

Use the output panel to distinguish an addon startup message from an error thrown later by a widget callback. **Reset simulation** lets you replay the same interaction from initial state. For code that depends on a documented API, compare **Preview source API references** with the actual Lua output. API references describe declarations for the selected build, while Lua output shows how the simulation ran. [Client profiles and API lookup](https://github.com/scarecr0w12/Goblinator/wiki/Client-profiles-and-API)

[Run a counter in Lua preview](https://github.com/scarecr0w12/Goblinator/wiki/Worked-examples#run-a-counter-in-lua-preview)

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
