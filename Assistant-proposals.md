# Assistant proposals

[[https://github.com/scarecr0w12/Goblinator/blob/main/docs/wiki/media/review-proposal.gif|alt=Full-screen review of a mock-generated QuestNotes addon, then a Lua preview click and counter update]]

This walkthrough uses the mock-generated QuestNotes example. Open [Assistant](https://github.com/scarecr0w12/Goblinator/wiki/Assistant) to connect a provider first.

## Build an addon from a description

1. Open a local folder where you want the new addon to live. In **Assistant Settings → Task**, choose **Build an addon**. Enter a new addon folder name, select a WoW target, and choose the workspace folder.
2. Describe the interface and what its controls should do, then click **Generate proposal**. For example, ask for a quest checklist with a text field and an Add button that appends a task. The model receives the description, addon name, and WoW target.
3. Review the proposed layout and the full `.lua`, `.xml`, and `.toc` files in **Addon Proposal**. Use **Run Lua preview** to test the proposed UI in the simulator. The Lua is also checked for syntax.
4. Click **Approve and create files** to write the reviewed files to the displayed folder and open the FrameXML in the designer. Existing folders are protected. Click **Discard proposal** to close the review and return to the description without making workspace changes.

Example prompt for a test project:

> Create a small quest checklist for the selected WoW target. Include a named FrameXML panel with an input and an Add button. Clicking Add should read the input, add non-empty text to a list, and clear the field. Keep the example self-contained and include the target TOC.

## Edit an existing addon

1. Open a file inside the addon in a local workspace. Select the client target in **Live View** and choose **Edit existing addon** in **Assistant Settings → Task**. Use **Refresh files** after switching to another addon.
2. Check the Lua and FrameXML files you want to share, describe the change, and click **Propose edits**. The model receives the selected source text, including unsaved content, and each file’s path relative to the addon. You can select up to 12 files with at most 64,000 characters per file and 128,000 total.
3. Review the changed lines in each file and the proposed layout. If multiple FrameXML files change, switch the layout in the preview panel. Click **Run Lua preview** to test the proposed Lua and FrameXML together before approval.
4. Click **Approve and apply edits** to put the changes into the source editors as one undoable operation. The workbench uses the normal Save and Auto Save settings. If a shared file changes on disk or in an editor while the proposal is open, generate a fresh proposal. **Discard proposal** closes the review without applying changes.

For a sample request, select the copied `StudioFixture.xml` and ask to change the Details button's horizontal anchor to `x="-18"`. Review the resulting diff before approving. Use Undo in the editor to roll back the approved edit.

[[https://github.com/scarecr0w12/Goblinator/blob/main/docs/wiki/media/edit-proposal.png|alt=Full-screen existing-addon proposal with changed files and a source diff]]

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
