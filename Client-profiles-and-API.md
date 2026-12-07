# Client profiles and API lookup

[[https://github.com/scarecr0w12/Goblinator/blob/main/docs/wiki/media/manifest.png|alt=Full-screen Live View with the addon manifest and target controls expanded]]

## Client profiles

These target settings are pinned to source snapshots. Changing the target controls TOC selection, proposal manifests, and the API catalog used in the assistant and preview.

| Target | Pinned build | Interface | Bundled offline API catalog |
| --- | --- | --- | --- |
| WoW Forever | `1.60.1.71139` | `16001` | 10,260 declarations |
| Retail | `12.1.7.71238` | `120107` | 10,341 declarations |
| Mists Classic | `5.5.4.71089` | `50504` | 7,435 declarations |
| Classic Era | `1.15.9.70576` | `11509` | 7,436 declarations |
| Burning Crusade Anniversary | `2.5.6.70577` | `20506` | 7,436 declarations |

## Check the manifest and file order

Open `StudioFixture.xml` or the addon's TOC and expand **Addon project** in Live View. Compare the TOC shown with the selected profile. In the sample, Retail selects `StudioFixture_Mainline.toc` and declares interface `120107`. Switch back to WoW Forever to see interface `16001` and that profile's ordered files.

## Look up WoW APIs

Open **Assistant Settings → WoW Reference**. Enter a symbol such as `UnitHealth`, an event such as `ADDON_LOADED`, or a namespace such as `C_Spell`. **Look up API** searches the current task target offline and shows signatures, pinned source links, and documented restrictions.

Select a second client and choose **Compare exact symbol**. Try comparing `UnitHealth` on Forever and Classic Era. The results show the declaration for each pinned build and identify differences or unresolved evidence. **Development guides** searches bundled workflows, including SavedVariables and native UI.

[[https://github.com/scarecr0w12/Goblinator/blob/v0.3.0/docs/wiki/media/wow-reference.png|alt=Goblinator WoW Reference showing the bundled build coverage and an API lookup]]

The assistant includes a bounded set of declarations from the lookup field, named symbols in the prompt, and calls in the Lua files you selected for editing. **API references used in this request** shows the evidence attached to the request. Clear the lookup field to omit that explicit query from later requests.

**Proposed Lua API references** identifies direct calls and literal event registrations in the changed Lua files. **Preview source API references** checks the actual Lua sources passed to the simulator, including editor buffers and proposal overlays. Both show build-pinned declarations and identify unresolved references. Read **Lua output** for the separate result of running an interaction in the simulator.

Use the linked declarations to check the build's documented contract. Templates, addon permissions, and runtime behavior require further source review or testing. [Coverage and catalog sources](https://github.com/scarecr0w12/Goblinator/blob/v0.3.0/docs/assistant-research.md#api-evidence-hierarchy)

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
