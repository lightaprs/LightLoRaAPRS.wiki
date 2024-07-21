## High Altitude (Weather) Balloon Tracker Mode

If you are planning to use our device [LightTracker Plus 1.0](https://github.com/lightaprs/LightTracker-Plus-1.0) as a backup tracker for a High Altitude Balloon project, do not forget to change following (highlighted in red rectangles) options.

**IMPORTANT:** _Do not use LightTracker Plus 1.0 as a primary tracker device if you can not control payload temperature. Lithium-Ion batteries does not perform well in harsh environments (especially in very low temperature) Since LightTracker Plus 1.0 has a 1 Watt radio module, during TX it needs stable and continuous 1.000 mA. We suggest [LightTracker 1.1 433MHz](https://github.com/lightaprs/LightTracker-1.1-433) for high altitude flights._

<img width="349" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/4ae20e03-9071-43d4-8fd0-7085ed93c1db">

### HAB Mode

**Symbol Code:** O (For balloon symbol on aprs.fi)

**GPS Mode:** Balloon (To increase altitude limit to 80.000 meters, default is 18.000 meters)

**Smart Beacon:** Disable (Balloon trackers should beacon regularly such as every 60 seconds, for this you should disable Smart Beaconing)

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/122fed59-26d1-44fb-9d79-a9cea4f77838)

