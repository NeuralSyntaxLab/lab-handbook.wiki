As part of monitoring and controlling the acoustic chamber environment, we use several components connected to an Arduino microcontroller controlled by a Raspberry Pi unit. 

Several components are connected to the Arduino: 

 * [DHT22 Temperature and humidity sensor](https://il.farnell.com/dfrobot/sen0137/dht22-temp-humidity-sensor-arduino/dp/3517874) - a digital component outputs a digital signal. 
 * [A light-dependent resistor](https://il.farnell.com/advanced-photonix/norps-12/light-dependent-resistor-1mohm/dp/327700?st=327700) -  an analog component connected in series with a resistor. Outputs an analog signal. 
 * [A 5V trigger relay module](https://il.farnell.com/mcm/83-17990/5v-trigger-relay-module-for-arduinoraspberry/dp/2801412?st=2801412) - receives a digital input turning on /off the light inside the acoustic chamber. 
 * A [Qwiic scale amplifier](https://www.sparkfun.com/products/15242) and a [500g mini load cell straight bar](https://www.digikey.co.il/en/products/detail/sparkfun-electronics/SEN-14728/9555602?s=N4IgTCBcDaILIEkByCAEAZA8gQQCKoGEBRddVAVgAZKBxVAZQBUAlbBGgCUdQCFtmQAXQC%252525252BQA) - this components serve as a scale to measure birds weight.

Every acoustic chamber has a relay module controlling the chamber's light cycle.
Except for the trigger relay module, the rest of the sensors are assembled in a box placed inside the acoustic chamber and connected to the Arduino via a [9-pin D-Sub](https://www.digikey.co.il/he/products/detail/mikroelektronika/MIKROE-2092/5804553?s=N4IgTCBcDaILIEkDSAlA8gUQLRgAwE4IBdAXyA) cable and a [connector](https://www.digikey.co.il/he/products/detail/assmann-wsw-components/A-DF-09-LL-Z/5051922).

## Components and tools for sensor box assembly:

 * DHT22 temperature and humidity sensor.
 * Light-dependent resistor (LDR).
 * 10 kilo-ohm resistor. 
 * A plastic box ([this for example](https://www.digikey.co.il/he/products/detail/bud-industries/CU-1943/439229))
 * Qwiic scale amplifier
 * 500g mini load cell straight bar
 * 9 pin D-Sub cable
 * 9 pin D-Sub connector 
 * Jumper wires
 * Holdering station
 * Hot glue gun
 * A tool to make holes in the plastic box (I used a soldering pencil, not from the soldering station!)
 * A multimeter
 * An electrical type (such as isolierband)

## Sensor box assembly
  * Make a small hole for the light-dependent resistor cable in the box lid.
  * Make a circular hole for the light-dependent resistor.
  * Make a small hole for the mini-load cell cables. 

Glued sensors onto the box with:
<img src="https://github.com/NeuralSyntaxLab/lab-handbook/assets/111876216/85f5a481-1bac-4484-97f3-9f1f4df31efc" width="200" height="400">

* Glue  the temperature and humidity sensor and the light-dependent resistor on to the box lid (as in the picture above)

* Make a hole for the D-Sub connector on the side of the box.

D-Sub connector connections:
<img src = "https://github.com/NeuralSyntaxLab/lab-handbook/assets/111876216/55b9be4e-38b1-48cc-af0b-07846da60cd7" width="300" height="200">


* If you have a male D-Sub connector, cut the male side of your D-Sub cable and expose its wires, or vice versa if you have a female D-Sub connector.

* Connect the D-Sub connector to the compatible side of the cable. At the connector back (the side that is not connected to the cable) there are 9 
  numbered soldering cups. 
  Using the multimeter, identify which soldering cup is connected to which exposed cable. 
  For example, touch the red wire with one end of the multimeter and the soldering cup with the other. If the multimeter made a bip sound, this means they 
  are connected.  

* Identify the soldering cup that is connected to the red D-Sub wire. This will be connected to the 5V input.
* Identify the soldering cup that is connected to the Black D-Sub wire. This will be connected to the ground input.


* Solder one leg of the LDR to one leg of the 10kohm resistor. This will be the output leg. Solder the other leg of the LDR to 5V input and the other leg of the 10 Kohm resistor to a ground. As in the picture below
<img width="400" alt="image" src="https://github.com/NeuralSyntaxLab/lab-handbook/assets/111876216/12172c92-33e1-450e-b885-49c7b61af875">

 * Solder the output leg to an individual cup. This will be connected to Arduino pin A0 via the D-Sub cable.
 * The [DHT22 sensor](https://il.farnell.com/dfrobot/sen0137/dht22-temp-humidity-sensor-arduino/dp/3517874), has a connector of itself and it comes with 
  a specific cable with red (5V input), black (ground input) and green (digital output) wires.As in the picture below :
<img width="300" alt="image" src="https://github.com/NeuralSyntaxLab/lab-handbook/assets/111876216/9496dd76-77f1-4c3d-a0f5-1931c2456bb7">

 * Solder the red wire to the 5V input, solder the black wire to the ground input, and solder the green wire to a desired soldering cup. This will be the digital input for the temperature and humidity that will connect to Arduino pin 8.
