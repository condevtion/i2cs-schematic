# I2C Sensors

## About

The repository contains a schematic for the I2C Sensors Board.

The board features three miniature digital sensors - [Goermicro](https://en.goermicro.com/) [SPL07-003](https://media.digikey.com/pdf/Data%20Sheets/Goertek%20Microelectronics%20PDFs/SPL07-003.pdf), [ScioSense](https://www.sciosense.com/) [ENS210](https://www.sciosense.com/wp-content/uploads/2025/09/ENS210-Datasheet.pdf), and [Broadcom](https://www.broadcom.com/) [APDS-9999](https://www.broadcom.com/products/optical-sensors/integrated-ambient-light-and-proximity-sensors/apds-9999). The sensors measure temperature, pressure, humidity, ambient light and color (RGB). They connected to a common I2C bus equipped with pull-up resistors and powered from a 1.8V to 3.3V source. The pressure and light sensors have dedicated interrupt pins. 
