## iGate Configuration

This page contains iGate Mode configurations. You must update the Callsign, Wi-Fi and APRS-IS settings and may keep the other options as they are.

_**IMPORTANT**: Don't forget to click on the "Update" button after making any changes to the options._

<img width="337" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/fd5905c8-519f-468f-9781-ff60ad13e137">

### iGate Configuration

**Callsign:** Your callsign with SSID

**Use GPS if Possible:** Enable this option if you want to use GPS location for your iGate (and if there is a GPS module connected to your device)

**GPS Timeout:** If GPS is enabled but can not acquire a GPS fix, following latitude and longitude values used after this timeout (seconds).

**Latitude:** Use Decimal Degrees (Google Maps format), for example: 33.816

**Longitude:** Use Decimal Degrees (Google Maps format), for example: -111.736

If you need a GPS Coordinate Converter, try this one: [https://boulter.com/gps/](https://boulter.com/gps/)

<img width="509" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/ccf1c00f-e39f-4d50-ab33-6ebd8086820f">

**Weather Station:** APRS Weather station mode is enabled using on board temperature and humidity sensor.

### Digi Configuration

<img width="264" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/0cd6f8ab-fda0-4fb7-9218-a0ab1f3b54ab">

**Repeat APRS Messages Only:** If this option is enabled, iGate repeat every packet which contains message data type identifier as follows:

**Repeat All Packets If APRS-IS Connection Lost:** If this option is enabled and internet connection is lost, iGate run as full digipeater mode and repeat all packets, not only message packets.

<img width="704" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/9e0a9e38-c258-4aa2-b347-ec51c4088412">

### APRS-IS Configuration

<img width="342" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/ba4b56a0-83f6-4276-a13a-9a2f9e9f343a">

**Active:** Enable APRS-IS Connection

**Passcode:** APRS-IS passcode generated with your Callsign

**Auto Server:** Enable auto APRS-IS [server selection based on your location](https://github.com/lightaprs/LightLoRaAPRS/blob/main/src/aprsis.cpp#L17).

**Server:** APRS-IS server used if auto server is not enabled.

**Port:** 14580

**Filter:** use your preferred filter or leave blank

### WiFi Configuration

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/b348a940-b5c9-4204-96ac-f22e88426e0f)

Add your WiFi info : SSID + password.

### Network Configuration

<img width="343" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/a82d54d4-93c4-4678-9a62-27558115da7a">

**Use DHCP:** If enabled, IP address automatically assigned by your gateway. If not, static IP address is used.