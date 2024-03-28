# Web (OTA) Firmware Update

This is the easiest way to update LightLoRaAPRS firmware for [LightTracker Plus](https://github.com/lightaprs/LightTracker-Plus-1.0) since you don't need a USB connection. All you need a computer with a Wi-Fi connection.

## 1. Download Latest Firmware

Download latest firmware (lightracker_plus_aprs_firmware_vX_X_X.zip) to your computer using the following link:[https://github.com/lightaprs/LightLoRaAPRS/releases](https://github.com/lightaprs/LightLoRaAPRS/releases) and extract *.bin files to any folder.

<img width="360" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/ac6b5f86-b4d2-49a7-97a9-bb1e4faab6f4">

## 2. Put Your Device in Setup Mode

To access the setup menu, first, put your device in setup mode. You can do this by resetting your device using the "**RESET**" button or by powering it off and on again. Upon startup (within 7 seconds), press the "**BOOT**" button three times. This action will put your device in setup mode, and you will see Access Point information on the OLED display if connected.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/eed5ee7e-6130-45c4-8827-445f2ecc2130)

## 3. Connect to Your Device's Wi-Fi Access Point:

Connect your computer to the following Access Point listed in your computer's Wi-Fi settings:

**SSID:** Light_Tracker_Plus

**Password:** Light12345

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/0a237cf8-3b3e-4241-a12d-861b39070cb3)

After connecting, type the following URL into your browser's address bar (preferably Chrome if possible) and press enter:

**URL:** http://192.168.4.1

## 4. Setup Menu

Click on the "**Web (OTA) Firmware Update**" option.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/ffaad96c-df4c-43c5-9c49-fbf0c7c06861)

## 5. Choose Firmware

_**IMPORTANT:** When you unzip the file, you will notice two different firmware files. One is named "**firmware_low_power_for_tracker_and_digipeater.bin**", which is compiled with a lower processor speed and thus consumes less power. However, it can only be used in Tracker and Digipeater modes. In iGate mode, a Wi-Fi connection is required, and lower processor speeds can cause issues. If you are specifically using the Tracker mode and battery consumption is important, you can upload this file. Otherwise use "firmware.bin"_

Select the "**firmware.bin**" file downloaded in the first step.

<img width="474" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/2db7dcd8-a3c6-4f3d-a8ad-51efc4f14534">

Then click on the "**Update**" button to start the update process.

<img width="460" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/c5d67dd4-6c10-4375-86a3-bf32c6a6498d">

Your device will restart automatically if the update process completes successfully.
