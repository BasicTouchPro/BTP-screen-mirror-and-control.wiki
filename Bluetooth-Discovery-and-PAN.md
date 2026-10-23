# Bluetooth Discovery and PAN

BTP Screen Control includes a Bluetooth Low Energy (BLE) discovery view and may support ADB connectivity over a Bluetooth Personal Area Network (PAN), depending on the phone and network configuration.

## Bluetooth LE Discovery

The Bluetooth discovery page scans for nearby Bluetooth Low Energy advertisements.

Depending on the information advertised by a device, the application may display details such as:

- Device name, when available.
- Bluetooth address, when available.
- Signal strength.

**BLE discovery alone does not enable Android screen mirroring or phone control.** ADB connectivity is required for scrcpy-based control.

## Bluetooth PAN Networking

Bluetooth PAN can provide a network path between a phone and a Windows computer when both devices support it.

To attempt this connection:

1. Pair the Android phone with Windows through Bluetooth settings.
2. Enable Bluetooth tethering on Android if supported.
3. Connect the PC to the phone's Bluetooth Personal Area Network.
4. Check whether Android Wireless Debugging or ADB is available over that network.
5. If supported, use the current IP address and connection port to connect.

## Limitations

- Bluetooth PAN support varies by phone and Windows Bluetooth adapter.
- Some networks do not expose ADB or mDNS discovery through PAN.
- Bluetooth LE advertisements do not establish an ADB session.
- A successful PAN network connection does not guarantee that scrcpy can control the phone.

If Bluetooth networking is unavailable, use USB or a supported Wi-Fi connection instead.

## Troubleshooting

- Confirm the phone is paired with Windows.
- Verify Bluetooth tethering is enabled where supported.
- Confirm the PC is connected to the phone's PAN.
- Check whether ADB is reachable through the network.
- If discovery fails, try a supported USB or Wi-Fi workflow.

---

[← Return to the BTP Screen Control Wiki Home](Home)