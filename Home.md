This repository is a fork of the Farm Data Relay System

Initial use case is monitoring a boat. Could definitely be broader than that but starting with a clear need all islanders have.

## Specific use cases:

1. A sensor with just a float switch and an internal battery. Possible have only a hearbeat every 24 hours and a wake-on-float-switch feature so the battery will last a long time and not even need a solar cell. A small solar cell attached to the project box would also be possible to extend the battery life without and extra installation effort given this type of device would most likely go in a small open boat.
2. A sensor with a float switch and other analogue inputs such as battery voltage. Currently my sensor for Renko doesn't have an internal battery as it runs off the boat's battery and monitors its state of charge. It could have an internal battery that is charged by the house battery to act as a UPS. Something that could be added to this setup is the ability to monitor the duty cycle of the boat's bilge pump. This means supplying the power to the bilge pump from the sensor unit. It would consume quite a bit of power due to the frequency of sampling. A low sample rate runs the risk of missing the times it is on and giving a misleading reading. Another option would be a clamp on current sensor like this https://core-electronics.com.au/non-invasive-current-sensor-30a.html?gad_source=1&gclid=CjwKCAiAmrS7BhBJEiwAei59i9q7wdbT4wKAvxP3a41Wx-wZCRek1-Pqgh2jl8e5Pg-3KpK2H1n69BoCvT0QAvD_BwE so the bilge circuit doesn't need to be modified.

## Modules needed on the board

1. ESP32
2. Buck converter to be able to be powered via 8-32v DC
3. Solar charger
4. LoRa transceiver
5. Isolated analogue and digital inputs 
6. Outputs?






