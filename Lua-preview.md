# Lua preview

[[https://github.com/scarecr0w12/Goblinator/blob/main/docs/wiki/media/lua-preview.png|alt=Full-screen Lua simulator showing a button, a tap counter, and callback output]]

Open a Lua, FrameXML, or TOC file and click **Run Lua preview** in Live View. The simulator uses the selected target’s TOC and current editor buffers. With an individual Lua file open, it can also run that file directly. In **Addon Proposal**, the same button runs the reviewed changes in memory over the addon sources.

Choose **Guild officer** from **Simulated character** for UI that needs guild privileges. Enter an addon's slash command in the preview command box and click **Run** to open a window it creates on demand. Click buttons, type into inputs, or change supported sliders to test the addon's Lua callbacks. **Lua output** displays `print()` messages and callback errors. **Reset simulation** reloads the source with fresh state. **Back to design** returns to the static canvas.

To preview an addon with required siblings, open the parent folder that contains the addon copies, then open the dependent addon's TOC. Live View renders supported addon-owned BLP and TGA textures, TTF and OTF fonts, and Lua widget styles. Its game state and startup timers are simulated. SavedVariables, Blizzard assets, and the full client API are outside the simulator's current coverage.

## Diagnose a load failure and edit a handler in RC.3

Open the intended TOC and select the WoW build. When loading fails, use the diagnostic's source button to open its file and line. Correct the entry in the editor and rerun. For a button that already renders, select **Find button handler**, click the button, edit the Lua callback, and choose **Rerun preview**. Reopen the simulated UI and click the button again to exercise your edit.

On a copy of Questie 12.18.0 with QuestieDB, open the parent folder, select `Questie_Forever.toc`, and enter `/questie` in Live View. The **Icons** tab opens its callback in `Questie/Modules/Options/QuestieOptionsWindow.lua`. [Three-addon qualification](https://github.com/scarecr0w12/Goblinator/blob/54c93cbc873801d6d8914d7e7e6d7c24d74d8a61/docs/windows-0.4.0-rc.3-qualification.md)

## Read the results

Use the output panel to distinguish an addon startup message from an error thrown later by a widget callback. **Reset simulation** lets you replay the same interaction from initial state. For code that depends on a documented API, compare **Preview source API references** with the actual Lua output. API references describe declarations for the selected build, while Lua output shows how the simulation ran. [Client profiles and API lookup](https://github.com/scarecr0w12/Goblinator/wiki/Client-profiles-and-API)

[Run a counter in Lua preview](https://github.com/scarecr0w12/Goblinator/wiki/Worked-examples#run-a-counter-in-lua-preview)

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
