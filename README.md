# Space Desk for Mac

[**Download Space Desk for Mac (.dmg)**](https://download.arm64.cloud/space-desk/macos/latest) · [GitHub mirror](https://github.com/arm64-cloud/space-desk-releases/releases/download/macos-0.1.55/SpaceDesk-0.1.55-macOS-arm64.dmg)

Requires Apple silicon and macOS 14 or later.

**Space Desk 0.1.55**

In **Recent Connections**, open the device’s **…** menu, then choose **Connection type**. You can use the local network, try UDP or TCP hole punching, connect over IPv6 or direct QUIC, or select a relay transport. WSS relay is available with the official service.

Your choice applies to this session, including reconnects. If the selected transport is unavailable, Space Desk reports the failure. The regular **Connect** button still follows your network settings.

Open **Help → Connection Diagnostics…** to see the peer address and the local network interface when available. Route details stay on this Mac and are excluded from uploads and exported reports.

After updating, open **Settings → General** on the receiving Mac. If **Sync Component…** appears next to **Remote access at login**, click it and approve the installation before restarting. You can leave the switch on.

If you are upgrading from 0.1.40 or earlier, sign in on the receiving Mac, open the new app in Applications, and re-enable **Remote access at login** in General settings.

For an ordinary screen lock, leave the receiver enabled. To try connecting after logout, use the official service, allow keyboard and mouse control, set a fixed password, and enable **Remote access at login** in General settings on the receiving Mac. This optional feature requires administrator approval and macOS permissions. It is disabled by default. Enter your Mac password on the system login screen. If automatic reconnection is unavailable, connect again after signing in. The FileVault preboot screen is unsupported.

Macs running 0.1.15 or earlier need to be updated before they can connect. Arrange another way to access unattended Macs before updating.

> Apple has not notarized this version. macOS may block the disk image or the app from opening.

## Installation

Open the disk image and drag **Space Desk** to **Applications**.

<img src="assets/install.png" alt="Drag the Space Desk icon on the left to the Applications folder on the right." width="608">

When copying finishes, eject the disk image and open **Space Desk** from **Applications**.
