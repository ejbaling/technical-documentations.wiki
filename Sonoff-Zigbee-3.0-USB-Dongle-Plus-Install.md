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

### Create MQTT User
Populate this section

### Install MQTT Broker
Populate this section

### Install Zigbee2MQTT (https://www.youtube.com/watch?v=4y_dDgo0i2g)
1. Go to Settings->Add-ons->Add-on Store
2. Click on the 3 dots at the top right, click Repositories
3. Copy and paste the following URL https://github.com/zigbee2mqtt/hassio-zigbee2mqtt
4. Click Add
5. Refresh your browser, you should the same as below

![Screenshot 2024-09-01 105030](https://github.com/user-attachments/assets/4e33baa7-4819-421d-a18d-13b5da439fd2)

6. Click Zigbee2MQTT and click Install

### Configure Zigbee2MQTT
1. Click the Configuration tab and enter the following
```
server: mqtt://core-mosquitto:1883
user: your-mqtt-user
password: password
```

2. Copy and paste the DEVLINK value from Settings->System->Hardware->ALL HARDWARE->ttyUSB0
```
port: /dev/serial/by-id/usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus_9cdcf402bfdbed11a854e72d62c613ac-if00-port0
adapter: ezsp (Add only if you get the "Error: Failed to connect to the adapter (Error: SRSP - SYS - ping after 6000ms)")
```
3: Click Save. Go back to the Info tab and click Start.
4. Check the log if you got any errors.







