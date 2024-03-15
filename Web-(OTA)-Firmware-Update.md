# Web (OTA) Firmware Update

This is the easiest way to update LightLoRaAPRS firmware for [LightTracker Plus](https://github.com/lightaprs/LightTracker-Plus-1.0) since you don't need a USB connection. All you need a computer with a Wi-Fi connection.

## 1. Download latest firmware

Download latest firmware (lightracker_plus_aprs_firmware_vX_X_X.zip) to your computer using [https://github.com/lightaprs/LightLoRaAPRS/releases](https://github.com/lightaprs/LightLoRaAPRS/releases) link and extract *.bin files to any folder.

<img width="360" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/ac6b5f86-b4d2-49a7-97a9-bb1e4faab6f4">

## 2. Put your device in Setup Mode

To access setup menu, first you need to put your device in setup mode. To do is, first reset you device using "**RESET**" button or power "OFF and ON". On startup (in 7 seconds) press "**BOOT**" button 3 times. This will put your device in setup mode and you will see Access Point information on OLED display if connected.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/eed5ee7e-6130-45c4-8827-445f2ecc2130)

## 3. Connect to your device Wi-Fi Access Point

Then connect your computer to following Access Point listed on your computer Wi-Fi settings.

**SSID:** Light_Tracker_Plus

**Password:** Light12345

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/0a237cf8-3b3e-4241-a12d-861b39070cb3)

After connection, type following url to your browser's address bar (prefer Chrome if possible) and enter.

**URL:** http://192.168.4.1

## 4. Setup Menu

Click on the "**Web (OTA) Firmware Update**" option.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/ffaad96c-df4c-43c5-9c49-fbf0c7c06861)

## 5. Choose Firmware

Choose **firmware.bin** file downloaded in first step.

<img width="474" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/2db7dcd8-a3c6-4f3d-a8ad-51efc4f14534">

Then click on the "**Update**" button to start update process.

<img width="460" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/c5d67dd4-6c10-4375-86a3-bf32c6a6498d">

Your device will restart automatically if update process completes successfully.
