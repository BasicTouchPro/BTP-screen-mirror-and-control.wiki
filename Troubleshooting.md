# Troubleshooting Guide

This guide covers common connection and resource issues in BTP Screen Control.

## No USB Device Detected

1. Confirm the USB cable supports data transfer.
2. Enable USB debugging on Android.
3. Unlock the phone and approve the authorization prompt.
4. Refresh the USB device list.
5. Install the manufacturer's official USB driver if necessary.

## Unauthorized Device

An `unauthorized` status means the computer has not been authorized by the Android device.

- Unlock the phone.
- Approve the USB debugging RSA prompt.
- Refresh the device list.

Only approve computers you trust.

## Wi-Fi Pairing Fails

- Confirm Wireless Debugging is enabled.
- Keep the phone's QR pairing screen open during pairing.
- Make sure the phone and computer use a trusted network.
- Check Windows Firewall and mDNS discovery.
- Retry using the current connection IP address and port if manual connection is supported.

Remember that the pairing port and connection port are different.

## ADB or scrcpy Resources Are Missing

BTP Screen Control requires the expected ADB and scrcpy resources.

- Open **Settings → Resources**.
- Check the reported resource status.
- Restore the complete required resource folders.
- Preserve helper DLLs, the scrcpy server, and upstream license notices.

Do not remove individual files from a resource distribution unless you know they are not required.

## The Control Window Closes Unexpectedly

- Check that ADB detects the device as authorized.
- Confirm the device is compatible with the bundled scrcpy version.
- Check that all required resources are present.
- Review **Settings → Diagnostics** for relevant error details.

## Bluetooth PAN Does Not Work

Bluetooth LE discovery is not an ADB connection.

- Check Bluetooth pairing and tethering.
- Confirm the PC has joined the phone's PAN.
- Check whether ADB connectivity is available through that network.
- Use USB or Wi-Fi if the phone or network does not support the required connectivity.

## Still Having Problems?

When reporting an issue, include:

- Windows version.
- Android device model and Android version.
- Connection method.
- Error message or relevant diagnostic details.

Avoid sharing private information, passwords, or authentication keys.

---

[← Return to the BTP Screen Control Wiki Home](Home)