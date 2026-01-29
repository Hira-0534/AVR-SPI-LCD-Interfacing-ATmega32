#**AVR Serial Port Programming & SPI Communication**
**Project Overview**
This project demonstrates the implementation of Serial Peripheral Interface (SPI) communication using an ATmega32 microcontroller. The system is designed as a Master-Slave architecture where the ATmega32 (Master) transmits data to a slave device and simultaneously receives a response, which is then displayed on a 16x2 LCD (LM016L).
**Features**
Full-Duplex Communication: Simultaneous data transmission and reception via MOSI and MISO lines.
High-Speed Transfer: Utilizes a dedicated clock line (SCK) for faster data rates compared to UART and I²C.
8-bit LCD Interfacing: Optimized for fast data transfer and simplified command sequencing.
Simulation Based: Designed and tested using Proteus and compiled with Keil µVision.

**SPI Protocol Characteristics**

Synchronous: Uses a shared clock (SCK) controlled by the Master.

Slave Management: Uses a dedicated Slave Select (SS) pin instead of device addressing, simplifying the hardware logic.

Distance: Optimized for short-range/on-board communication.
**Implementation Details**
*#LCD Initialization**
The LCD is configured in 8-bit mode with a 2-line display. Precise timing delays are used between commands to prevent garbage characters and ensure stable output.
**SPI Logic**
The SPI module is initialized in Master Mode with a frequency of $F_{osc}/16$. Data exchange occurs byte-by-byte within the SPI_Transmit function, which waits for the SPIF (SPI Interrupt Flag) to be set before returning the received data.
**Simulation Results**
The project was simulated in Proteus where the SPI Debugger Tool was used to monitor real-time traffic. The successful exchange of Hex values (e.g., 0x48 for 'H') was verified, and the corresponding characters were displayed accurately on the LM016L LCD.
**author**
hira shahid
