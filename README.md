### Hi, I’m XzLotus 👋

#### I write firmware in C and like to follow a signal all the way from the wire to the code.

I soldered and tested an [EtherCAT motor drive](https://github.com/XzLotus/EtherCATMotorDriver) and shared the communication and peripheral drivers here on GitHub.

- 🔍 Follow a Modbus request from [RS-485 reception via DMA](https://github.com/XzLotus/EtherCATMotorDriver/blob/main/ports/n32/rs485.c) to [frame parsing and exception handling](https://github.com/XzLotus/EtherCATMotorDriver/blob/main/src/protocol/modbus.c).
- 🔌 See how the MCU [talks to the EtherCAT controller over QSPI](https://github.com/XzLotus/EtherCATMotorDriver/blob/main/ports/n32/qspi.c).
- ⚙️ On my bench: `STM32`, `N32`, `Keil MDK`, and `VS Code`.
- 🌱 Lately, I’ve been tracing how **FreeRTOS** picks the next task and learning how **Hall sensors** guide field-oriented motor control.
