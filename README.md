# Space Desk for Mac

[**Download Space Desk for Mac (.dmg)**](https://download.arm64.cloud/space-desk/macos/latest) · [GitHub mirror](https://github.com/arm64-cloud/space-desk-releases/releases/download/macos-0.1.48/SpaceDesk-0.1.48-macOS-arm64.dmg)

Requires Apple silicon and macOS 14 or later.

**Space Desk 0.1.48**

After the Mac owner signs in at the login window, Space Desk can reconnect to the desktop in the same window. Update both Macs to 0.1.48 and turn on automatic reconnection on the controlling Mac. Space Desk waits up to 30 seconds and uses the saved Space Desk password. If you have not saved it, enter the fixed Space Desk password when prompted.

Space Desk now listens for release notifications. When automatic updates are enabled, it checks the signed update feed after receiving a newer build number. You can still check for updates manually.

After updating, open **Settings → General** on the receiving Mac. If **Sync Component…** appears next to **Remote access at login**, click it and approve the installation before restarting. You can leave the switch on.

If you are upgrading from 0.1.40 or earlier, sign in on the receiving Mac, open the new app in Applications, and re-enable **Remote access at login** in General settings.

For an ordinary screen lock, leave the receiver enabled. To try connecting after logout, use the official service, allow keyboard and mouse control, set a fixed password, and enable **Remote access at login** in General settings on the receiving Mac. This optional feature requires administrator approval and macOS permissions. It is disabled by default. Enter your Mac password on the system login screen. If automatic reconnection is unavailable, connect again after signing in. The FileVault preboot screen is unsupported.

Macs running 0.1.15 or earlier need to be updated before they can connect. Arrange another way to access unattended Macs before updating.

> Apple has not notarized this version. macOS may block the disk image or the app from opening.

## Installation

Open the disk image and drag **Space Desk** to **Applications**.

<img src="assets/install.png" alt="Drag the Space Desk icon on the left to the Applications folder on the right." width="608">

When copying finishes, eject the disk image and open **Space Desk** from **Applications**.
