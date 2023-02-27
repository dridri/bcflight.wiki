# Sensors

## Supported sensors

✅ Implemented <br/>
❌ Not implemented <br/>
🚫 Does not exist

#### IMUs
|        Manufacturer        |             IC             |    Implemented Protocol    | Gyroscope | Accelerometer | Magnetometer |          Comment           |
|----------------------------|----------------------------|----------------------------|-----------|---------------|--------------|----------------------------|
|  InvenSense                |          ICM-42605         |        SPI<br/>I2C         |    ✅      |       ✅       |      ❌       |Recommended chip. <br/> Driver should be compatible with any ICM4xxxx chip|
|  InvenSense                |          ICM-20608         |            I2C             |    ✅      |       ✅       |      ❌       |Uses MPU6050 driver         |
|  InvenSense                |           MPU-9250         |            I2C             |    ✅      |       ✅       |      ❌       |Uses MPU6050 driver         |
|  InvenSense                |           MPU-9150         |            I2C             |    ✅      |       ✅       |      ❌       |Uses MPU6050 driver         |
|  InvenSense                |           MPU6050          |            I2C             |    ✅      |       ✅       |      ❌       ||
|  STMicroelectronics        |           LSM303           |            I2C             |    ✅      |       ✅       |      ❌       ||
|  STMicroelectronics        |           L3GD20H          |            I2C             |    ✅      |       ✅       |      🚫       ||


#### ADCs
|        Manufacturer        |             IC             |    Implemented Protocol    |          Comment           |
|----------------------------|----------------------------|----------------------------|----------------------------|
|      Texas Instruments     |           ADS1015          |            I2C             ||
|      Texas Instruments     |           ADS1115          |            I2C             |Uses ADS1015 driver|
