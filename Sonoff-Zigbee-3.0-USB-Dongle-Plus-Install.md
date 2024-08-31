Hardware: Sonoff Zigbee 3.0 USB Dongle Plus
OS: Proxmox VM

There are 2 passthrough methods in order to use the dongle for the Proxmox VM.
1. Pass the USB Device ID to the VM (recommended for Zigbee/Z-Wave/Bluetooth Dongles)
2. Pass the USB Port to the VM

Will use the method 1 as recommended.

### USB Device ID Passthrough
1. Select the Home Assistant VM from the left list under your node.
2. Click Hardware in the middle pane
3. Click Add at the top and click USB Device
4. In the popup window, select Use Vendor/Device ID
5. Select your device from the list
6. Click Add

![Screenshot 2024-09-01 101956](https://github.com/user-attachments/assets/218da640-d31f-486e-80d9-af272535d523)

7. You will see the device added with its ID at the end of the hardware list
8. Done

Reference: https://smarthomescene.com/guides/how-to-passthrough-usb-devices-to-home-assistant-in-proxmox/