# Getting started

## Install or upgrade on Windows

1. Open the [0.3.1 release](https://github.com/scarecr0w12/Goblinator/releases/tag/v0.3.1) on GitHub.
2. Download `Goblinator-Setup-0.3.1-x64.exe` and its `.sha256` file. From the download folder in PowerShell, run `Get-FileHash .\Goblinator-Setup-0.3.1-x64.exe -Algorithm SHA256` and compare the digest with the first field in the checksum file.
3. Close any open Goblinator windows, run setup, and open **Goblinator** from Start. The unsigned installer upgrades the app using the existing profile. To remove the application, go to **Settings → Apps → Installed apps** and choose **Goblinator**. The profile and addon folders are kept.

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
