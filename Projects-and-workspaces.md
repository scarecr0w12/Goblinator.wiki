# Projects and workspaces

[[https://github.com/scarecr0w12/Goblinator/blob/main/docs/wiki/media/projects.png|alt=Full-screen Goblinator Projects picker]]

Launching Goblinator normally opens **Projects**. Choose a recent project, use **Open folder** for a single addon, or choose **Open workspace file** for a saved `.code-workspace` or `.theia-workspace`. The picker shows up to five recent projects and stays out of the editor after you open one. To switch later, choose **File → Open Project…**. Goblinator asks about unsaved changes through the workbench's usual reload flow.

Use **New addon project** to enter an addon name, a WoW target, and an existing parent folder. **Create and open** writes a separate addon folder with `<Name>.lua`, `<Name>.xml`, and `<Name>.toc`. Open the XML in Explorer to start editing the starter frame. Choose a distinct directory for each addon so its source, editor state, and assistant context stay associated with the right files.

To work with companion addons together, use **File → Add Folder to Workspace…**, then **File → Save Workspace As…**. The next time you open the saved file, its folders appear together in Explorer. Goblinator remembers the Live View target for the selected folder or saved workspace. Starting with an explicit folder or workspace file argument opens it directly.

## Import an addon in RC.3

Choose **Import addon**, browse to the development folder that contains its matching TOC, and select the WoW target. **Import and open** opens the source in place. If you want a model connection, select **Set up an LLM connection after opening**. For Questie and other addons that require sibling folders, open their shared AddOns parent to make both visible to Live View.

## Create a small addon

Choose **New addon project**, enter `QuestChecklist` as the addon name, pick **WoW Forever** as the target, and select a writable parent folder. Choose **Create and open**. The new folder contains `QuestChecklist.toc`, `QuestChecklist.lua`, and `QuestChecklist.xml`. Open the XML in Explorer and continue with [the designer](https://github.com/scarecr0w12/Goblinator/wiki/FrameXML-designer).

If the folder already exists, choose a different addon name or open the existing folder with **Open folder**. For companion addons, save a multi-root workspace so you can reopen the same combination later. In Live View, check the TOC of the addon you are currently editing. [Client profiles and API lookup](https://github.com/scarecr0w12/Goblinator/wiki/Client-profiles-and-API)

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
