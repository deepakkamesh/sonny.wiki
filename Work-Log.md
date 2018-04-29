## 2018-04-24
Added a function to control lidar power enable pin via cli. Trying to isolate the issue where with lidar there is possibly too much power draw that is likely causing issues with I2c data reads from the pic controller. Turning off the lidar power seems to solve the data read error.

## 2018-04-25
The problem with I2C read, I suspect thats because the pic resets when there is a power overload causing I2C failure.
