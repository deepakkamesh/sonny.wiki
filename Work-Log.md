## 2018-04-30
Reduce I2c Failures by adding a goroutine to process the I2c communication. This has reduced error rates but they still persist. Mitigated by introducing time delay between I2c commands to pic. Looking at the returned radar image, there is a potential issue with the calculations of grid occupied. They need to be validated.

## 2018-04-28
More updates on the I2C failures. It appears the bus is overloaded; if the data_monitor is stopped, then the errors reduce. At this point it does not seem to be related to power.

## 2018-04-25
The problem with I2C read, I suspect thats because the pic resets when there is a power overload causing I2C failure.

## 2018-04-24
Added a function to control lidar power enable pin via cli. Trying to isolate the issue where with lidar there is possibly too much power draw that is likely causing issues with I2c data reads from the pic controller. Turning off the lidar power seems to solve the data read error.

