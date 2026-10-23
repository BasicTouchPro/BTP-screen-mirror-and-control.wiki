# USB Connection Guide

This guide explains how to connect an Android phone to BTP Screen Control using a USB cable.

## Before You Begin

Make sure you have:

- BTP Screen Control installed on your Windows PC or laptop.
- An Android phone.
- A USB cable that supports data transfer.
- USB debugging enabled on your phone.

## Step-by-Step Instructions

1. Open **Settings → About phone** on your Android device.
2. Enable **Developer options**. The exact steps may vary by manufacturer.
3. Open Developer options and enable **USB debugging**.
4. Connect your phone to the computer using a data-capable USB cable.
5. Unlock your phone and approve the USB debugging authorization prompt.
6. Open BTP Screen Control.
7. Select **USB devices** and refresh the device list.
8. Once the device is authorized and detected, launch the control window.

## If Your Device Shows Unauthorized

- Unlock the phone.
- Check for the USB debugging authorization prompt.
- Approve the computer's RSA key.
- Refresh the device list.

## If Your Device Is Not Detected

- Try another USB cable or USB port.
- Confirm the cable supports data transfer.
- Check that USB debugging is enabled.
- Install the phone manufacturer's official USB driver if required.
- Ensure the bundled ADB resources are present.

## Security Reminder

USB debugging allows an authorized computer to communicate with your Android device through ADB. Only authorize computers you trust.

Disable USB debugging when it is no longer needed.

---

[← Return to the BTP Screen Control Wiki Home](Home)