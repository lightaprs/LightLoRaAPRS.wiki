## Frequently Asked Questions

### Q. Is 70cm LoRa APRS compatible with the 2m classic APRS system?

A. Unfortunately, no. The LoRa APRS system uses 433.775 MHz worldwide (with some exceptions), while the legacy AFSK APRS system uses 144.800 MHz in Europe and 144.390 MHz in North America. Additionally, the modulations are different, so they are not compatible. You cannot use a LoRa Tracker with a 2m APRS iGate.

### Q. Why should I use 433 MHz LoRa APRS instead of legacy 144 MHz AFSK APRS ? 

A. There are several reasons :) First of all, setting up a LoRa APRS iGate or Digipeater is easier and cheaper than AFSK APRS. Second, a LoRa receiver can successfully receive and decode a useful LoRa signal up to 20 dB below the noise level, resulting in a receiver sensitivity of a maximum of -149 dBm. This is a significant improvement compared to the maximum FSK sensitivity of approximately –125 dBm to -130 dBm. With the FSK receiver, the signal can only be successfully decoded if the useful signal is approximately.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/97de10fe-2029-4f51-b0f3-bda3c6501793)

Finally, LoRa modules have much better energy consumption compared to AFSK radio modules.

### Q. If I purchase LightTracker Plus, should I also install LoRa APRS firmware?

A. No, you shouldn't. The LightTracker Plus is shipped preloaded with LoRaAPRS software. All you need to do is configure it using the web interface.

### Q. What about updates, how can I upload the latest updates ?

A. It's also very easy; the most convenient way is the use [Web (OTA) Firmware Update](https://github.com/lightaprs/LightLoRaAPRS/wiki/Web-(OTA)-Firmware-Update) method.