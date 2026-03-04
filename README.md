## 8086 Embedded Systems & Hardware Interfacing

A collection of embedded system projects and hardware interfacing simulations for the Intel 8086 Microprocessor.

**Language:** x86 Assembly (MASM)

**Simulation:** Proteus 8 Professional


### Overview

**`8259-hardware-interrupts/`**
  Replaced polling with hardware interrupts using the 8259 PIC to acquire real-time sensor data from an ADC0804 and transmit it via 8251 USART.

**`adc-dac-motor-control/`**
  Built a closed-loop system where DC motor speeds dynamically scale based on analog light sensor (LDR) data processed through ADC and DAC converters.

**`8251-serial-communication/`**
  Established a 9600 baud UART serial connection to receive, filter (A-Z only), encrypt and transmit data.

**`8255-7segment-display/`**
  Interfaced a hardware keypad and a 7-segment display using the 8255 PPI and memory-based lookup tables.

