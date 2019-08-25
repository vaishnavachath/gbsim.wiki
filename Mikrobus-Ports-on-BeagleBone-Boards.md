## Overview


```mikroBUS™``` is an add-on board standard that offers maximum expandability with the smallest number of pins.The mikroBUS™ socket comprises a pair of 1×8 female headers with a proprietary pin configuration and silkscreen markings. The pinout (always laid out in the same order) consists of three groups of communications pins (SPI, UART and I2C), six additional pins (PWM, Interrupt, Analog input, Reset and Chip select), and two power groups (+3.3V and 5V).

![mikrobus](https://github.com/beagleboard/pocketbeagle/wiki/images/mikrobus-socket-pinout.jpg)

## Mikrobus ports on Pocket Beagle
The Expansion Headers on PocketBeagle have been designed to accept up to two Click Boards added to the header pins at the same time.
![Mikrobus port on Pocketbeagle](https://github.com/beagleboard/pocketbeagle/wiki/images/46fig-PB-Mikro.png)
### Mikrobus Port 1
| Pin/Bus | Value | 
| -------------  | -------------  | 
| Analog  | P1_02  |
| Reset | P1_04 |
| SPI Chip Select  | P1_06 |
| SPI Clock | P1_08 |
| SPI Master Input Slave Output  | P1_10 |
| SPI Master Output Slave Input |  P1_12 |
| I2C SDA | P2_11  |
| I2C SCL | P2_09 |
| UART TX | P2_07 |
| UART RX | P2_05 |
| Hardware Interrupt | P2_03 |
| PWM Output | P2_01 |
| SPI BUS | SPI1.0 |
| I2C BUS | i2c-1 |
| UART | UART4 |
### Mikrobus Port 2
| Pin/Bus | Value | 
| -------------  | -------------  | 
| Analog  | P2_35  |
| Reset | P2_33 |
| SPI Chip Select  | P2_31 |
| SPI Clock | P2_29 |
| SPI Master Input Slave Output  | P2_27 |
| SPI Master Output Slave Input |  P2_25 |
| I2C SDA | P1_26  |
| I2C SCL | P1_28 |
| UART TX | P1_30 |
| UART RX | P1_32 |
| Hardware Interrupt | P1_34 |
| PWM Output | P1_36 |
| SPI BUS | SPI2.1 |
| I2C BUS | i2c-2 |
| UART | UART0 |
## Mikrobus port on Techlab Cape and Gamepup Cape
The Mikrobus port on the Techlab Cape corresponds to the Mikrobus port 1 on pocketbeagle and on the Gamepup Cape it corresponds to the Mikrobus port 2 on the pocketbeagle.
 
## Mikrobus ports on Beaglebone Black Mikrobus Cape

The mikroBUS cape is an extension for Beaglebone Black, This simple cape has four mikroBUS sockets that allow you to connect more than 130 different types of click boards to BeagleBone. 

```Note : The jumpers under the cape must be configured to choose between SPI/UART on port 3```

![Mikrobus Cape](https://cdn1-shop.mikroe.com/img/product/beaglebone-mikrobus-cape/beaglebone-mikrobus-cape-large_default-12x.jpg)

### Mikrobus Port 1

| Pin/Bus | Value | 
| -------------  | -------------  | 
| Analog  | P9_39  |
| Reset | P9_12 |
| SPI Chip Select  | P9_28 |
| SPI Clock | P9_31 |
| SPI Master Input Slave Output  | P9_29 |
| SPI Master Output Slave Input |  P9_30 |
| I2C SDA | P9_20  |
| I2C SCL | P9_19 |
| UART TX | P9_21 |
| UART RX | P9_22 |
| Hardware Interrupt | P9_15 |
| PWM Output | P9_14 |
| SPI BUS | SPI2.0 |
| I2C BUS | i2c-2 |
| UART | UART3 |
### Mikrobus Port 2

| Pin/Bus | Value | 
| -------------  | -------------  | 
| Analog  | P9_40  |
| Reset | P9_23 |
| SPI Chip Select  | P9_42 |
| SPI Clock | P9_31 |
| SPI Master Input Slave Output  | P9_29 |
| SPI Master Output Slave Input |  P9_30 |
| I2C SDA | P9_20  |
| I2C SCL | P9_19 |
| UART TX | P9_24 |
| UART RX | P9_26 |
| Hardware Interrupt | P9_41 |
| PWM Output | P9_16 |
| SPI BUS | SPI2.1 |
| I2C BUS | i2c-2 |
| UART | UART1 |

### Mikrobus Port 3

| Pin/Bus | Value | 
| -------------  | -------------  | 
| Analog  | P9_37  |
| Reset | P8_14 |
| SPI Chip Select  | P9_17 |
| SPI Clock | P9_22 |
| SPI Master Input Slave Output  | P9_21 |
| SPI Master Output Slave Input |  P9_18 |
| I2C SDA | P9_20  |
| I2C SCL | P9_19 |
| UART TX | P9_24 |
| UART RX | P9_26 |
| Hardware Interrupt | P8_18 |
| PWM Output | P8_19 |
| SPI BUS | SPI1.0 |
| I2C BUS | i2c-2 |
| UART | UART1 |

### Mikrobus Port 4

| Pin/Bus | Value | 
| -------------  | -------------  | 
| Analog  | P9_38  |
| Reset | P8_16 |
| SPI Chip Select  | P8_10 |
| SPI Clock | P9_31 |
| SPI Master Input Slave Output  | P9_29 |
| SPI Master Output Slave Input |  P9_30 |
| I2C SDA | P9_20  |
| I2C SCL | P9_19 |
| UART TX | P9_13 |
| UART RX | P9_11 |
| Hardware Interrupt | P8_17 |
| PWM Output | P8_13 |
| SPI BUS | SPI2.2 |
| I2C BUS | i2c-2 |
| UART | UART2 |