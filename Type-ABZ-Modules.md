The [Type ABZ](https://www.murata.com/en-us/products/connectivitymodule/lpwa/overview/lineup) is a popular LoRaWAN modem developed and sold by Murata. The module combines STMicro's [STM32 L0](https://www.st.com/en/microcontrollers-microprocessors/stm32l0-series.html) microcontroller (ARM Cortex-M0+ core) with Semtech's [SX1276](https://www.semtech.com/products/wireless-rf/lora-core/sx1276) LoRa transceiver. The module is available in two hardware configurations that differ in the MCU model used:
1. [STM32L082](https://www.st.com/en/microcontrollers-microprocessors/stm32l082cz.html) (Type ABZ-078) 
1. [STM32L072](https://www.st.com/en/microcontrollers-microprocessors/stm32l072cz.html) (Type ABZ-091, Type ABZ-093, Type ABZ-102, Type ABZ-104)

STM32L082 has hardware AES-128 acceleration, STM32L072 does not. Both configurations offer 192 KB of flash, 20 KB of SRAM, and 6 KB of EEPROM.

The modules can be purchased with or without proprietary firmware. The variants that include firmware may not be user-reprogrammable. The reprogrammable variants are known as "OpenMCU". The open firmware from this Github repository can only be programmed into Type ABZ modules with an open MCU. As of 2022, Murata offers the following firmware variants:
1. [Type ABZ-078](https://www.murata.com/en-us/products/connectivitymodule/lpwa/overview/lineup/type-abz-078) (OpenMCU, no firmware)
1. [Type ABZ-091](https://www.murata.com/en-us/products/connectivitymodule/lpwa/overview/lineup/type-abz) (OpenMCU, no firmware)
1. [Type ABZ-093](https://www.murata.com/en-us/products/connectivitymodule/lpwa/overview/lineup/type-abz-093) (Murata Modem firmware)
1. [Type ABZ-102](https://www.murata.com/en-us/products/connectivitymodule/lpwa/overview/lineup/mq100-mq200) ([Comcast MachineQ](https://machineq.com/) firmware)
1. [Type ABZ-104](https://www.murata.com/en-us/products/connectivitymodule/lpwa/overview/lineup/type-abz-104) (Semtech firmware, pre-provisioned for Semtech [LoRa Cloud](https://www.loracloud.com))

Our AT command interface is designed to be largely compatible with the proprietary Murata Modem firmware included in Type ABZ-093. The documentation for the AT interface provided by Murata Modem firmware is available from [myMurata](https://my.murata.com). Accessing the corresponding section of myMurata requires an activation code. The code can be purchased together with the [STMicro Discovery Kit](https://www.st.com/en/evaluation-tools/b-l072z-lrwan1.html).