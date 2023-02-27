# Sensors

## Supported sensors

✅ Implemented <br/>
❌ Not implemented yet <br/>
🚫 Does not exist

#### IMUs
|        Manufacturer        |             IC             |    Implemented Protocol    |     Gyroscope    |   Accelerometer  |   Magnetometer   |          Comment           |
|----------------------------|----------------------------|----------------------------|------------------|------------------|------------------|----------------------------|
|  InvenSense                |          ICM-42605         |<center>SPI<br/>I2C</center>|<center>✅</center>|<center>✅</center>|<center>❌</center>|Recommended chip. <br/> Driver should be compatible with any ICM4xxxx chip|
|  InvenSense                |          ICM-20608         |    <center>I2C</center>    |<center>✅</center>|<center>✅</center>|<center>❌</center>|Uses MPU6050 driver         |
|  InvenSense                |           MPU-9250         |    <center>I2C</center>    |<center>✅</center>|<center>✅</center>|<center>❌</center>|Uses MPU6050 driver         |
|  InvenSense                |           MPU-9150         |    <center>I2C</center>    |<center>✅</center>|<center>✅</center>|<center>❌</center>|Uses MPU6050 driver         |
|  InvenSense                |           MPU6050          |    <center>I2C</center>    |<center>✅</center>|<center>✅</center>|<center>❌</center>||
|  STMicroelectronics        |           LSM303           |    <center>I2C</center>    |<center>✅</center>|<center>✅</center>|<center>❌</center>||
|  STMicroelectronics        |           L3GD20H          |    <center>I2C</center>    |<center>✅</center>|<center>✅</center>|<center>🚫</center>||


#### ADCs
|        Manufacturer        |             IC             |    Implemented Protocol    |          Comment           |
|----------------------------|----------------------------|----------------------------|----------------------------|
|      Texas Instruments     |           ADS1015          |    <center>I2C</center>    ||
|      Texas Instruments     |           ADS1115          |    <center>I2C</center>    |Uses ADS1015 driver|


#### Barometers / Altimeters
|        Manufacturer        |             IC             |    Implemented Protocol    |          Comment           |
|----------------------------|----------------------------|----------------------------|----------------------------|
|            Bosch           |           BMP180           |    <center>I2C</center>    ||
|            Bosch           |           BMP280           |    <center>I2C</center>    ||


#### Distance sensors
|        Manufacturer        |             IC             |     Implemented Protocol    |          Comment           |
|----------------------------|----------------------------|-----------------------------|----------------------------|
|                            |          HC-SR04           |<center>timed pulses</center>||


#### GPSes
Any Linux-supported USB/UART GPS should work out of the box as BCFlight uses **gpsd** client library which directly relies on Linux kernel.
