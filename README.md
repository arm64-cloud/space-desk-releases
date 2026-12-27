# Space Desk for Mac

[**Download Space Desk for Mac (.dmg)**](https://download.arm64.cloud/space-desk/macos/latest) · [GitHub mirror](https://github.com/arm64-cloud/space-desk-releases/releases/download/macos-0.1.43/SpaceDesk-0.1.43-macOS-arm64.dmg)

Requires Apple silicon and macOS 14 or later.

**Space Desk 0.1.43**

The macOS login window and the desktop now start the same receiver engine. Each session keeps its own credentials and permissions. This release changes how clicks and keystrokes are delivered at the login window and hides gesture controls there.

Update both Macs to see input status in advanced diagnostics. A check mark confirms that Space Desk sent an event to macOS. To check the result, click the password field, type one test character and delete it. Keep another way to reach the Mac until you have tested both actions after restarting.

After upgrading from 0.1.40 or earlier, sign in on the receiving Mac, open the new app in Applications, and re-enable **Remote access at login** in General settings.

For an ordinary screen lock, leave the receiver enabled. To try connecting after logout, use the official service, allow keyboard and mouse control, set a fixed password, and enable **Remote access at login** in General settings on the receiving Mac. This optional feature requires administrator approval and macOS permissions. It is disabled by default. Enter your Mac password on the system login screen, then reconnect to the desktop. The FileVault preboot screen is unsupported.

Macs running 0.1.15 or earlier need to be updated before they can connect. Arrange another way to access unattended Macs before updating.

> Apple has not notarized this version. macOS may block the disk image or the app from opening.

## Installation

Open the disk image and drag **Space Desk** to **Applications**.

<img src="assets/install.png" alt="Drag the Space Desk icon on the left to the Applications folder on the right." width="608">

When copying finishes, eject the disk image and open **Space Desk** from **Applications**.
