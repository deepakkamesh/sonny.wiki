## 2018-04-24
Added a function to control lidar power enable pin via cli. Trying to isolate the issue where with lidar there is possibly too much power draw that is likely causing issues with I2c data reads from the pic controller. Turning off the lidar power seems to solve the data read error.

## 2018-04-25
The problem with I2C read, I suspect thats because the pic resets when there is a power overload causing I2C failure.

## 2018-04-28
More updates on the I2C failures. It appears the bus is overloaded; if the data_monitor is stopped, then the errors reduce. At this point it does not seem to be related to power.
