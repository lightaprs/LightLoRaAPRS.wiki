## Common Configuration

This page contains settings which are used common for all three modes (Tracker, iGate and Digipeater) 

_**IMPORTANT**: Don't forget to click on the "Update" button after making any changes to the options._

<img width="379" alt="image" src="https://github.com/user-attachments/assets/fb0a65ed-f34c-4f35-9a2f-a7092a7d19ad">

| Option | Description |
|---|---|
| Debug | Enables detailed logging to Serial Console. |
| Device Mode | Select Tracker, iGate or Digi (Default is Tracker) <br> to change the device mode.|
| Device Model | Select LightTracker Plus 1.0, LightGateway (Solar) Plus 1.0, LightGateway 1.0 <br> to change the device model.|
| Metric System | Disable this option if you need Imperial units <br> this option does not affect calculations. Visual only, no effect on calculations |
| Temperature Sensor Correction (Celcius) | If you want to use the on-board temperature sensor <br> as an ambient sensor, you need to calibrate it using this correction value.|
| Humidity Sensor Correction (%) | If you want to use the on-board humidity sensor <br> as an ambient sensor, you need to calibrate it using this correction value. |

If you purchased LightGateway 1.0, do not forget to change Device Mode and Device Model settings.

<img width="386" alt="image" src="https://github.com/user-attachments/assets/f76253c5-2a52-4e60-86c2-0dc9b5a7fea8">

------------------------

<img width="340" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/0dada72e-f013-4351-b4d3-37591a390275">

| Option | Description |
|---|---|
| Always On | If false it will turn on the screen only when TX or RX |
| Display Timeout (secs)  | Time before turning it off after transmitting or receiving a packet |
| Turn 180: | Turn 180 degrees the OLED screen |

------------------------

<img width="339" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/94fe1a33-e40f-4c32-94cc-e7a076270c98">

Do not change the LoRa parameters above. These are standard parameters required for the LoRa APRS system, and most LoRa APRS devices run with these parameters. Especially, do not change the Power value. The SX1268 module has a maximum value of 22 dBm, but the LightTracker Plus LoRa module has a built-in LNA, amplifying it to 30 dBm.