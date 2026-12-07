# FrameXML designer

[[https://github.com/scarecr0w12/Goblinator/blob/main/docs/wiki/media/move-frame.gif|alt=Full-screen walkthrough of dragging the StudioFixture frame, with the XML anchor updating, then undoing the edit]]

Open `StudioFixture.xml` to work with a layout you can change safely. Use **Scene** for a styled preview or **Grid** to see positions more clearly. Zoom is available from 50% to 200%. Use **Goblinator: Show FrameXML Preview** from the command palette to reopen Live View.

## Place and wire controls

1. With a FrameXML document open, click **+ Frame**, **+ Button**, **+ Input**, **+ Text**, or **+ Checkbox**. An empty `<Ui />` document also works. **Insert into** offers **Automatic**, **Canvas**, and the available frames. Automatic places frames on the canvas and other widgets in the selected or enclosing frame when available. Text uses a frame’s artwork layer and requires a frame.
2. Click a widget on the canvas or in **Outline** to select it. **Select parent** moves the selection up the hierarchy.
3. Select a button. In **On Click**, choose **Show**, **Hide**, **Toggle visibility**, or **Clear input**, select the target, and click **Apply action**. Clear input is offered with input targets. Targets are unique, named controls in the open XML.
4. Click **Test actions** to try the supported visual actions, type into an input, or toggle a checkbox. Test state resets when you return to design. Use **Run Lua preview** to test Lua callbacks.
5. Click **Open code** to jump to the widget or its inline Lua handler. Hand-edited handlers remain editable in the source editor. Once their body differs from the generated pattern, the inspector shows them as custom and preserves them.

Creation, action edits and frame movement share the editor’s normal Undo history. The app uses the WoW FrameXML source and keeps these changes in the current buffer until you save.

## Move a widget

Drag the selected frame or use the arrow keys after focusing it. Hold **Shift** to nudge by ten units. The editor updates the literal anchor and keeps the change in its normal Undo history. Use **Outline** to select nested controls, or **Open code** to jump to the XML.

## Place controls with the pointer

Drag a control from the Live View toolbar onto the canvas while a writable FrameXML file is open. The outline shows the drop position. **Automatic** uses the frame under the pointer, and **Canvas** places a top-level widget. **Snap to 8 px** aligns the new anchor to the grid. Clicking a toolbar button still adds the control at its default position. Undo removes the last placement from the source buffer.

[Try a complete visual-action example](https://github.com/scarecr0w12/Goblinator/wiki/Worked-examples#wire-a-button-to-clear-an-input)

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
