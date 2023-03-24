# Hardwario Tower LoRa Module

The Tower [LoRa Module](https://shop.hardwario.com/lora-module/) has a TypeABZ-78 module, i.e., the open MCU variant based on STM32L082. The schematic can be found [here](https://github.com/hardwario/twr-hardware/blob/master/out/bc-module-lora/bc-module-lora-rev-1-4-sch.pdf).

This platform uses GPIO PA12 (pin 1) to control power to VDD_TCXO (pin 48). The factory reset pin GPIO PB15 (pin 14) is disconnected. USART1 (GPIO PA9+10, pins 18+19) is connected to an unpopulated header on the top of the PCB. The SWD interface (GPIO PA13+14, pins 41+42) is connected to an unpopulated SWD connector on the bottom of the PBC. SX1276 DIO4 (pin 10) is connected to GPIO PA5 (pin 21). BOOT (pin 43) and MCU_NRST (pin 34) are connected to the unpopulated header.

The "detachable LPUART" and "factory reset pin" features are not needed. Firmware flashing can take place over USART1, USART2, or SWD.

# Hardwario Chester

The Chester platform has a TypeABZ-78 module, i.e., the open MCU variant based on STM32L082.

This platform uses GPIO PA12 (pin 1) to control power to VDD_TCXO (pin 48). The factory reset pin GPIO PB15 (pin 14) is disconnected. USART1 (GPIO PA9+10, pins 18+19) is connected to the host MCU. The SWD interface (GPIO PA13+14, pins 41+42) is connected to an SWD port. SX1276 DIO4 (pin 10) is connected to GPIO PA5 (pin 21). BOOT (pin 43) and MCU_NRST (pin 34) are connected to the host MCU.

The "detachable LPUART" and "factory reset pin" features are not needed. Firmware flashing can take place over USART1, USART2, or SWD.

# Arduino MKR WAN 1300

The [MKR WAN 1300](https://store-usa.arduino.cc/products/arduino-mkr-wan-1300-lora-connectivity) platform has a TypeABZ-78 module, i.e., the open MCU variant based on STM32L082. The schematic can be found [here](https://content.arduino.cc/assets/MKRWANV1.0_sch.pdf).

VDD_TCXO (pin 48) is hardwired to VDD, i.e., the TCXO IC is permanently powered on. The factory reset pin GPIO PB15 (pin 14) is connected to the host MCU. USART1 (GPIO PA9+10, pins 18+19) is routed to test points (i.e., disconnected). The SWD interface (GPIO PA13+14, pins 41+42) is connected to SWD test points. SX1276 DIO4 (pin 10) is disconnected. BOOT (pin 43) and MCU_NRST (pin 34) are connected to the host MCU.

The "detachable LPUART" feature is not needed since the platform does not have an on-board flash. The "factory reset pin" feature should be disabled to avoid conflicts with the on-board SPI bus. The control of the TCXO pin should be disabled in the firmware.

# Arduino MRK WAN 1310

