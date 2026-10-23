# Wi-Fi Connection Guide

BTP Screen Control supports wireless ADB connection workflows for compatible Android devices.

## Requirements

- A compatible Android phone.
- A Windows PC or laptop running BTP Screen Control.
- A trusted local Wi-Fi network.
- Wireless Debugging support on the Android device.

## Pair Using a QR Code

For Android 11 and later, the following workflow is generally available:

1. Connect your phone and computer to the same trusted Wi-Fi network.
2. Open Android **Settings → Developer options → Wireless debugging**.
3. Select **Pair device with QR code**.
4. Open BTP Screen Control and select **Wi-Fi**.
5. Click **Generate QR code for phone**.
6. Scan the QR code using the phone's Wireless Debugging pairing interface.
7. Keep the pairing screen open while the application discovers and pairs with the phone.
8. Refresh the device list if necessary.

The exact menu names may vary by Android manufacturer.

## Manual Connection

If automatic discovery fails:

1. Open the main Wireless Debugging screen on Android.
2. Find the current IP address and connection port.
3. Enter the IP address and connection port in BTP Screen Control.
4. Select **Connect**.

**Important:** The pairing port and connection port are different. When manually connecting an already paired device, use the connection port.

## Troubleshooting

**The phone cannot be discovered**
- Confirm both devices are connected to the same trusted network.
- Keep Wireless Debugging enabled.
- Check Windows Firewall and local network restrictions.
- Check whether mDNS discovery is available on the network.

**The connection fails**
- Verify the current IP address and connection port.
- Ensure the device has been paired successfully.
- Check that the ADB resources are available.

**The connection stops working**
- Android may change the wireless debugging endpoint after reconnecting or restarting Wireless Debugging.
- Check the current endpoint and reconnect.

## Security Reminder

Use Wireless Debugging only on trusted networks. Disable it when you no longer need it, and remove pairings you no longer trust.

---

[← Return to the BTP Screen Control Wiki Home](Home)