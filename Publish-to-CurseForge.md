# Publish to CurseForge

In **0.4.0-rc.3**, use **File → Publish to CurseForge** to send a release to an existing World of Warcraft project. You need its numeric project ID, upload permission and a CurseForge **author API token**. Goblinator remembers the project ID per workspace folder. The token stays in the publishing session. [CurseForge author API](https://support.curseforge.com/support/solutions/articles/9000197321-curseforge-upload-api)

1. Save the files you intend to release and select the workspace folder. Leave the package path as `.` for a simple addon with a matching TOC, or enter the relative path to its folder or a built ZIP.
2. For an addon that uses `.pkgmeta`, external libraries, multiple sibling addons, or custom assets, select the ZIP produced by your normal packaging step. Each top-level addon folder needs its own matching manifest.
3. Enter the project ID. Use **Load WoW versions** with your author token, or enter the CurseForge game-version IDs you already know. Select alpha, beta or release, enter the changelog, and optionally add dependency relations. **Hold for manual release after approval** gives you control over publication timing.
4. Choose **Review release package**. Check the project, channel, file count, paths and SHA-256. The upload sends those reviewed bytes. To pick up subsequent source edits, review the package again.
5. Choose **Upload reviewed release to CurseForge** and record the returned file ID. If the connection drops after submission, check the project's Files page before retrying.

![RC.3 reviewing a three-file addon ZIP before upload](https://raw.githubusercontent.com/scarecr0w12/Goblinator/54c93cbc873801d6d8914d7e7e6d7c24d74d8a61/docs/wiki/media/rc3-curseforge.png)

To revise an existing release, choose **Update an existing file’s metadata**, enter its file ID and release details, then review and apply the changes. The update sends metadata only. The preview was tested against a local upload server. A held alpha on an authorized CurseForge project remains the live acceptance check.

[Windows qualification](https://github.com/scarecr0w12/Goblinator/blob/54c93cbc873801d6d8914d7e7e6d7c24d74d8a61/docs/windows-0.4.0-rc.3-qualification.md) · [Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
