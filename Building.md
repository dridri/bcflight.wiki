This tutorial is a step-by-step guide on how to build a quadcopter from hardware to software configuration.

<h1 align="center">Hardware</h1>

## Hardware list
Here are the parts that you will need :

* quadcopter frame ( carbon fiber is preferred, as it is lighter and stronger )
* 4x ESCs
* 4x brushless motors
* low-noise 5V regulator
* Raspberry Pi ( 4 cores ones are preferred )
* radio module ( wifi / nRF24L01 / SX127x / RFM95(W) )
* IMU (Inertial Measurement Unit) or separate gyroscope and accelerometer units
* I2C/SPI Voltmeter module 
* [optional] Current sensor (optional but highly recommended to preserve battery life)
* [optional] Raspberry Pi camera
* [optional] 5.8GHz analog video transmitter

For sensors units, go to [Sensors](Sensors) to see the supported list.

### Example
Here are the parts used for the test quadcopter :
* ZMR250 frame
* 4x DYS XM20A ESCs (flashed with BLHeli, DampedLight enabled)
* 4x Multistar Elite 2204-2300KV motors
* Generic 5V UBEC
* Raspberry Pi 3
* NiceRF Lora1276F30 (SX1276 500mW chip)
* MPU9150 (gyroscope + accelerometer + magnetometer)
* ADS1015 (ADC/Voltmeter)
* ACS709 (current sensor, Vout connected to ADS1015 input-1)
* Raspberry Pi official camera v2.1 (8MP, Sony IMX219 sensor) + wide-angle lens
* ImmersionRC Tramp HV 5.8GHz Video Transmitter

## Wiring
### Diagram
This is the basic wiring diagram (based on current test setup) :

[![diagram](https://raw.githubusercontent.com/dridri/bcflight/master/misc/bcflight_bb.png)](https://raw.githubusercontent.com/dridri/bcflight/master/misc/bcflight_bb.png)

Since the wiring can rapidly be fuzzy, creating a shield to plug on the raspberry pi could be a good solution

### Raspberry Pi's GPIO ports list (current test setup) :
* BCM 2 (I²C SDA) connected to sensors I²C data line
* BCM 3 (I²C SCL) connected to sensors I²C clock line
* BCM 17 connected to RFM95W reset pin (used to reset the radio chip)
* BCM 27 connected to RFM95W interrupt pin (used to detect incoming data)
* BCM 18 connected to ESC 1 PWM/oneshot/multishot/dshot input
* BCM 23 connected to ESC 2 PWM/oneshot/multishot/dshot input
* BCM 24 connected to ESC 3 PWM/oneshot/multishot/dshot input
* BCM 25 connected to ESC 4 PWM/oneshot/multishot/dshot input
* BCM 10 (SPI MOSI) connected to RFM95W MOSI pin
* BCM 9 (SPI MISO) connected to RFM95W MISO pin
* BCM 11 (SPI SCLK) connected to RFM95W SCLK pin
* BCM 8 (SPI CE0) connected to RFM95W CS pin

Of course most of the GPIO pins (except I²C and SPI) can be interchanged as they are configurable in the config.lua file of flight controller


(next part coming soon...)