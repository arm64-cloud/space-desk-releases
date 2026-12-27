# Space Desk for Mac

[**Download Space Desk for Mac (.dmg)**](https://download.arm64.cloud/space-desk/macos/latest) · [GitHub mirror](https://github.com/arm64-cloud/space-desk-releases/releases/download/macos-0.1.42/SpaceDesk-0.1.42-macOS-arm64.dmg)

Requires Apple silicon and macOS 14 or later.

**Space Desk 0.1.42**

Open **Settings → Access** to review permissions and services on this Mac. You can see which permissions are missing, open the relevant settings, or test direct screen access. The test captures one frame without saving or transmitting it.

When you enable **Remote access at login**, Space Desk checks screen capture and keyboard and mouse permissions before requesting administrator approval. The login window now waits for a screen frame and an input source before reporting that it is ready. macOS may still ask for confirmation.

If you already enabled remote access in 0.1.41, open **Settings → Access** on the receiving Mac and click **Verify** next to **Direct Screen Access** before restarting.

After upgrading from 0.1.40 or earlier, sign in on the receiving Mac, open the new app in Applications, and re-enable **Remote access at login** in General settings.

Keep another way to reach the Mac until you have tested both clicking and typing at the login window after restarting.

For an ordinary screen lock, leave the receiver enabled. To try connecting after logout, use the official service, allow keyboard and mouse control, set a fixed password, and enable **Remote access at login** in General settings on the receiving Mac. This optional feature requires administrator approval and macOS permissions. It is disabled by default. Enter your Mac password on the system login screen, then reconnect to the desktop. The FileVault preboot screen is unsupported.

Macs running 0.1.15 or earlier need to be updated before they can connect. Arrange another way to access unattended Macs before updating.

> Apple has not notarized this version. macOS may block the disk image or the app from opening.

## Installation

Open the disk image and drag **Space Desk** to **Applications**.

<img src="assets/install.png" alt="Drag the Space Desk icon on the left to the Applications folder on the right." width="608">

When copying finishes, eject the disk image and open **Space Desk** from **Applications**.
