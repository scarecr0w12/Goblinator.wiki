# Getting started

## Install or upgrade on Windows

1. Open the [0.2.0 release](https://github.com/scarecr0w12/Goblinator/releases/tag/v0.2.0) while signed in to GitHub with repository access.
2. Download and run `Goblinator-Setup-0.2.0-x64.exe`. Choose an installation directory and open **Goblinator** from the Start menu. The release also provides a SHA-256 checksum. Run `Get-FileHash .\Goblinator-Setup-0.2.0-x64.exe -Algorithm SHA256` in PowerShell and compare the digest with the release checksum.
3. Use the installer to upgrade. The workbench uses the existing local profile. To remove the application, go to **Settings → Apps → Installed apps** and choose **Goblinator**. The profile and addon folders are kept.

## Open the bundled sample

Copy the `StudioFixture` folder from `resources\app.asar.unpacked\fixture\` inside the installed or portable application directory to your own workspace. The source checkout has the same sample in `spikes/theia-desktop/fixture/StudioFixture`.

1. Select **Open folder** on the Projects page and select the copied `StudioFixture` directory.
2. Open `StudioFixture.xml` in Explorer. The editor opens in the center and **Live View** shows the layout on the right.
3. Expand **Addon project** in Live View to see the selected target, manifest, and file order.
4. Drag the main frame in Live View. The XML anchor updates in the editor. Focus the editor and press **Ctrl+Z** to undo the move.

[[https://github.com/scarecr0w12/Goblinator/blob/main/docs/wiki/media/workbench.png|alt=Full-screen XML source and Live View designer with StudioFixture open]]

Open **File → Open Project…** to return to the project picker. For a clean addon folder of your own, follow [Projects and workspaces](https://github.com/scarecr0w12/Goblinator/wiki/Projects-and-workspaces).

[Source builds and Windows packaging](https://github.com/scarecr0w12/Goblinator/blob/main/docs/build-and-release.md)

[Wiki home](https://github.com/scarecr0w12/Goblinator/wiki/Home)
