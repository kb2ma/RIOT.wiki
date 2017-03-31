This app collects the temperature from an MCP9808 temperature sensor. RIOT includes support for the JEDEC JC42.4 standard, and the MCP9808 complies with the standard.

# Hardware
We connect the Adafruit [MCP9808 breakout board](https://www.adafruit.com/products/1782) to a SAMR21 Xplained Pro board via I2C. The pins are:

| Function | SAMR21 | MCP9808 |
| -------- | ------ | ------- |
| I2C SCL  | PA17   | SCL     |
| I2C SDA  | PA16   | SDA     |
| 3.3V     | VCC    | Vdd     |
| Ground   | GND    | Gnd     |

# Firmware
We use the [test code](https://github.com/RIOT-OS/RIOT/tree/master/tests/driver_jc42) in RIOT.