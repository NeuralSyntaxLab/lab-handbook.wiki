As part of monitoring and controlling the acoustic chamber environment, we use several components connected to an Arduino microcontroller controlled by a Raspberry Pi unit. 

Several components are connected to the Arduino: 

 * [DHT22 Temperature and humidity sensor](https://il.farnell.com/dfrobot/sen0137/dht22-temp-humidity-sensor-arduino/dp/3517874) - a digital component outputs a digital signal. 
 * [A light-dependent resistor](https://il.farnell.com/advanced-photonix/norps-12/light-dependent-resistor-1mohm/dp/327700?st=327700) -  an analog component connected in series with a resistor. Outputs an analog signal. 
 * [A 5V trigger relay module](https://il.farnell.com/mcm/83-17990/5v-trigger-relay-module-for-arduinoraspberry/dp/2801412?st=2801412) - receives a digital input turning on /off the light inside the acoustic chamber. 
 * TODO: add information about the scale.

Every acoustic chamber has a relay module controlling the chamber's light cycle.
Except for the trigger relay module, the rest of the sensors are assembled in a box placed inside the acoustic chamber and connected to the Arduino via a [9-pin D-Sub](https://www.digikey.co.il/he/products/detail/mikroelektronika/MIKROE-2092/5804553?s=N4IgTCBcDaILIEkDSAlA8gUQLRgAwE4IBdAXyA) cable and a [connector](https://www.digikey.co.il/he/products/detail/assmann-wsw-components/A-DF-09-LL-Z/5051922).

## Components and tools for sensor box assembly:

 * DHT22 temperature and humidity sensor.
 * Light-dependent resistor.
 * 1 kilo-ohm resistor. 
 * A plastic box ([this for example](https://www.digikey.co.il/he/products/detail/bud-industries/CU-1943/439229))
 * 9 pin D-Sub cable
 * 9 pin D-Sub connector 
 * Jumper wires
 * Holdering station
 * Hot glue gun
 * A tool to make holes in the plastic box
 * A multimeter

## Sensor box assembly



