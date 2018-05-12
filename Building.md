This tutorial is a step-by-step guide on how to build a quadcopter from hardware to software configuration.

<h1 align="center">Hardware</h1>

## Hardware list
Here are the parts that you will need :

* quadcopter frame ( carbon fiber is preferred, as it is lighter and stronger )
* 4x ESCs
* 4x brushless motors
* Raspberry Pi ( 4 cores ones are preferred )
* radio module ( wifi / nRF24L01 / SX127x / RFM95(W) )
* IMU (Inertial Measurement Unit) or separate gyroscope and accelerometer units
* Voltmeter 
* [optional] Current sensor (optional but highly recommended to preserve battery life)
* [optional] Raspberry Pi camera
* [optional] 5.8GHz analog video transmitter

For sensors units, go to [Sensors](Sensors) to see the supported list.

### Example
Here are the parts used for the test quadcopter :
* ZMR250 frame
* 4x DYS XM20A ESCs (flashed with BLHeli, DampedLight enabled)
* 4x Multistar Elite 2204-2300KV motors
* Raspberry Pi 3
* NiceRF Lora1276F30 (SX1276 500mW chip)
* MPU9150 (gyroscope + accelerometer + magnetometer)
* ADS1015 (ADC/Voltmeter)
* ACS709 (current sensor, Vout connected to ADS1015 input-1)
* Raspberry Pi official camera v2.1 (8MP, Sony IMX219 sensor) + wide-angle lens
* ImmersionRC Tramp HV 5.8GHz Video Transmitter

## Wiring
This is the basic wiring diagram :

[![diagram](https://raw.githubusercontent.com/dridri/bcflight/master/misc/bcflight_bb.png)](https://raw.githubusercontent.com/dridri/bcflight/master/misc/bcflight_bb.png)


(Next parts coming soon...)