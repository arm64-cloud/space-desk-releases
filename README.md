# Space Desk for macOS

[**Download Space Desk for Mac · Build 69 (.dmg)**](https://github.com/arm64-cloud/space-desk-releases/releases/download/macos-0.1.0-69/SpaceDesk-0.1.0-69-macOS-arm64.dmg)  
Apple silicon · macOS 14 or later · [Verify the download](https://github.com/arm64-cloud/space-desk-releases/releases/download/macos-0.1.0-69/SpaceDesk-0.1.0-69-macOS-arm64.dmg.sha256) · [All releases](https://github.com/arm64-cloud/space-desk-releases/releases)

> **Test builds** use an Apple Development certificate and have not been notarized by Apple. macOS may block the first launch after a browser download. See [Apple’s guidance on opening downloaded apps](https://support.apple.com/102445).

## Install Space Desk

1. Open the downloaded **DMG** in Finder.
2. Drag **Space Desk** onto the **Applications** folder in the installer window.
3. Wait for the copy to finish, eject the disk image, then open **Space Desk** from Applications.

Space Desk can connect to another Mac or receive remote assistance. If you enable incoming connections, follow the in-app prompts for Screen Recording and Accessibility.

## Test automatic updates

[Download Build 68 (.dmg)](https://github.com/arm64-cloud/space-desk-releases/releases/download/macos-0.1.0-68/SpaceDesk-0.1.0-68-macOS-arm64.dmg) to test the update to [Build 69](https://github.com/arm64-cloud/space-desk-releases/releases/tag/macos-0.1.0-69). Install Build 68 using the steps above and leave the main app running with an internet connection. Sparkle checks for updates, verifies the download, and restarts the app when remote sessions have ended. You can also check for updates from the Space Desk menu.

Before switching installations, choose **Fully Quit Space Desk** (完全退出 Space Desk) from the menu bar. If incoming connections are enabled, macOS will ask you to authenticate. Pressing ⌘Q quits only the controller.

## Enterprise deployments

[Download the standalone sda agent · Build 69 (.zip)](https://github.com/arm64-cloud/space-desk-releases/releases/download/macos-0.1.0-69/sda-0.1.0-69-macOS-arm64.zip). Extract `sda.app` and use the configuration provided by your organization. Run only one receiving service per Mac login. The standalone agent has its own update menu and signing key.

## Release files

Use the **DMG** for a manual Space Desk installation. The SpaceDesk ZIP and the two XML feeds are used by Sparkle. Each DMG has a matching `.sha256` file. The ZIP checksums are in `SHA256SUMS`.

This repository contains downloads and release information only.
