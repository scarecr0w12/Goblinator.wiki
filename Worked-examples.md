# Worked examples

Use a copy of the bundled [StudioFixture](https://github.com/scarecr0w12/Goblinator/wiki/Getting-started#open-the-bundled-sample) for these exercises.

## Wire a button to clear an input

1. Open `StudioFixture.xml` and select the outer frame in Live View.
2. Choose **+ Input** and **+ Button** with **Insert into → Automatic**. The generated named controls appear in the XML. Move them apart if their anchors overlap.
3. Select the new button in **Outline**. In **On Click**, choose **Clear input**, select the input you created, and click **Apply action**.
4. Click **Test actions**. Type text into the new input and click the new button. The input clears.
5. Return to design and use **Open code** to inspect the generated handler. Save the XML to keep the changes or undo them in the editor.

[FrameXML designer](https://github.com/scarecr0w12/Goblinator/wiki/FrameXML-designer)

## Run a counter in Lua preview

1. Open `Preview.lua` in the copied sample. Replace its editor contents with the Lua below.
2. With `Preview.lua` active, select **Run Lua preview**. Click **Count taps** twice. **Lua output** should show `Tap count: 1` and `Tap count: 2`.
3. Select **Reset simulation** and click again. The first output is `Tap count: 1`.
4. Choose **Back to design**. Close the scratch edit without saving, or save it in your copy.

```lua
local frame = CreateFrame("Frame", "GoblinatorCounterDemo", UIParent)
frame:SetSize(220, 112)
frame:SetPoint("CENTER")

local button = CreateFrame("Button", "GoblinatorCounterButton", frame)
button:SetSize(120, 32)
button:SetPoint("CENTER")
button:SetText("Count taps")

local taps = 0
button:SetScript("OnClick", function()
    taps = taps + 1
    print("Tap count: " .. taps)
end)
```

[Lua preview](https://github.com/scarecr0w12/Goblinator/wiki/Lua-preview) · [Assistant proposal exercise](https://github.com/scarecr0w12/Goblinator/wiki/Assistant-proposals)

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
