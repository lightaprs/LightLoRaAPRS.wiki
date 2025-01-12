# LightTracker Plus Software Update Guide using ESPTool

If you have the [LightTracker Plus](https://github.com/lightaprs/LightTracker-Plus-1.0/) and need a software update, you can perform the update using one of the following methods.

**NOTE:** If the methods below seem difficult and you have a computer with Wi-Fi capability at home, you can update more easily using [the method described in this link](https://github.com/lightaprs/LightLoRaAPRS/wiki/Web-(OTA)-Firmware-Update).

<img src="https://raw.githubusercontent.com/lightaprs/LightTracker-Plus-1.0/main/images/lighttracker_plus_with_antenna.jpg" width="600">

## 1) Downloading the Firmware (Software) File
You can download the latest software by clicking on the zip file of the latest version as shown below from https://github.com/lightaprs/LightLoRaAPRS/releases. While this page was prepared, the most current version was **v1.0.4**, but if there is a newer version available at the time you read this, you can download it.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/d91debcc-f684-48af-9786-559e327574e9)

After downloading the zip file in the format **lightracker_plus_aprs_firmware_vX_X_X.zip** to your computer, you can proceed to the next step by extracting it.

## 2) Putting the Device into Programming Mode (Boot + Reset)
Before loading software onto the device, you need to connect it to your computer via a USB cable and then put the device into programming mode while it is powered on. To enter programming mode, **first** hold down the "BOOT" button, then press the "RESET" button, and finally release both buttons.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/0ef39ae7-91a8-4fa5-83a8-313c6efb2637)

After this process, the screen will freeze, meaning the existing software on the device will not run, and the device will become ready for programming. If you are using a Windows operating system and have successfully entered programming mode for the device, you will hear a sound similar to unplugging and re-plugging the USB cable from the computer.

## 3) ESPTOOL - Firmware Upload via Web Interface
The easiest way to upload firmware to ESP32-based devices is through Chrome using the following address. This way, you won't need to install any programs on your computer.

[https://espressif.github.io/esptool-js/](https://espressif.github.io/esptool-js/)

When you open the above link with Chrome on your computer, you will see a page like the one below.

<img width="542" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/498c6030-bf2b-4a41-b0b9-d4eed99d7b33">

On the opened page, first, click the "Connect" button, and you will see a popup window like the one below.

<img width="469" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/d023d95f-9810-4188-9f5f-5e800dee2062">

In the popup window above, select the line that says "**USB JTAG/serial debug unit**" and then click the "**Connect**" button.

**IMPORTANT NOTE:** If you do not see a line that says "**USB JTAG/serial debug unit**," either you may not have put your device into programming mode as described in the first step, or the Device Manager in the Windows operating system has not granted access permission to the USB connection.

<img width="686" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/bb5f0caa-0d53-40c6-96d3-170218ef744b">

After clicking "**Connect**," if you see the messages highlighted within the red frame in the black console screen on the main page, it means your device is ready to receive firmware (software) upload.

<img width="580" alt="image" src="https://github.com/user-attachments/assets/cddadd4a-3fae-4d35-b7c0-c0192eb386c1" />

Now you are ready to add the files in following order but before selecting files, you should first change the address values for every file:

**0x0**      -> bootloader.bin

**0x8000**   -> partitions.bin

**0x10000**  -> firmware.bin

**0x670000** -> spiffs.bin

After adding all addresses and selecting the related files, click the "**Program**" button as shown in the screenshot below.

<img width="426" alt="image" src="https://github.com/user-attachments/assets/cef244e6-41b8-4b34-9367-14b4f02bae5d" />

Then, the firmware uploading process to the device begins. After about 7-8 seconds, you should see a log at the bottom of the console screen like the one below.

<img width="628" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/01f97ff6-7cce-413c-8086-42165e1d3004">

Now you can check whether the new software is in operation by turning your device off and on. When the device first starts up, it briefly displays the "Version" information on the screen. If the version displayed on the screen matches the one you installed, the update process has been successful.
