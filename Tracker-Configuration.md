## Tracker Configuration

This page contains Tracker Mode configurations. You must at least update the callsign setting and may keep the other options as they are.

_**IMPORTANT**: Don't forget to click on the "Update" button after making any changes to the options._

<img width="345" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/f02a5440-b3c3-4dbc-9a13-9f25fa17fd7f">

### Beacon Configuration

**Callsign:** Your callsign with SSID

**Symbol Code:** Symbol code displayed on aprs.fi Default is car ">". For other symbols [http://www.aprs.net/vm/DOS/SYMBOLS.HTM](http://www.aprs.net/vm/DOS/SYMBOLS.HTM)

**Symbol Table:** For alternatif symbols use. Default table is "/"

**Path:** WIDE1-1 is being used as the default path for sending beacons and messages.

**Non-Smart Interval:** If SmartBeacon is not enabled, this interval is used for between two transmits. Default is 60 seconds.

**GPS Mode:** On-board GPS module (Quectel L80-R) supports 4 different GPS mode.

<img width="325" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/88c0e4bd-2c03-4204-9e7b-8b4c7bef9d8b">

**Send Altitude:** If true the tracker sends altitude in the encoded GPS data. Default is true.

**Send TX Count:** If true tracker sends transmit count since power up. Default is false.

**Send Temperature:** If true the tracker sends temperature in APRS comment. Default is true.

**Send Humidity:** If true the tracker sends humidity in APRS comment. Default is true.