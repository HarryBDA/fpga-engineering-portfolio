# System Architecture

### Block Diagram

![System Block Diagram](system_block_diagram.png)
<br>
Figure 1: System Block Diagram.

### Overview

The system consists of an FPGA development board (see [../../../docs/hardware-platforms.md](../../../docs/hardware-platforms.md)) and a laptop running a terminal application. The FPGA development board is connected to the laptop via a USB cable, which is used for UART serial communication.

The communication interface is controlled by the FPGA. Consequently, the system can only be reset on the FPGA development board, which is therefore the only device equipped with a dedicated reset button.

### FPGA Module Structure

The RTL design within the FPGA is divided into the following modules:
- uart_controller_top
- receiver
- transmitter

The uart_controller_top module acts as the top-level module and coordinates the receiver and transmitter modules.

This modular structure separates the UART receiver and transmitter functionalities into independent modules. This improves the separation of concerns, simplifies development and testing, and makes the design easier to maintain and extend.

---

### Parameterisation

| Parameter | Description | Default Value |
|-----------|-------------|---------------|
| `CLK_FREQ` | Clock frequency of the system | 100000000 |
| `BAUD_RATE` | Baud rate for UART communication | 115200 |
| `OVERSAMPLING_FACTOR` | Number of samples per bit | 16 |
| `CLKS_PER_SAMPLE` | Number of clock cycles per sample | ( `CLK_FREQ` / `BAUD_RATE` ) / `OVERSAMPLING_FACTOR` |
| `DATA_BITS` | Number of data bits per character | 8 |

---

## Receiver
![UART Receiver Finite State Machine](rx_fsm.png)
<br>
Figure 2: Finite State Machine for the UART receiver.

The UART receiver is controlled by a Finite State Machine (FSM) consisting of four states: IDLE, START_BIT, DATA_BITS, and STOP_BIT. The FSM controls the sequence in which incoming serial data is processed. At any point in the FSM a reset signal will revert the state to IDLE. The FSM states are descibed as follows:

1. IDLE: This is the default state of the FSM. The reciever waits for the incomming transmission signal to give a start bit (logic low). The FSM then clears all previous error signals and moves onto the START_BIT state.

2. START_BIT: The reciever waits till the mid point of the UART frame and re-checks weather the start bit is still active. If the start bit is no longer active the code will treat it as a glitch and return to idle. If the start bit is valid, the FSM transitions to the DATA_BITS state.

3. DATA_BITS: The reciever reads each incoming data bits seqentially and stores them in a byte. Once all the data bits have been recieved, the FSM transitions to the STOP_BIT state.

4. STOP_BIT: The reciever checks whether the stop bit is valid. If the stop bit is invalid the receiver asserts an error signal to indicate that the UART frame was not recieved correctly. If the stop bit is valid the reciever checks whether the previous byte has been acknowledged. If the byte has not been acknowledged, an overrun signal is produced to indicate the previous bit is not yet acknowledged.

---

## Transmitter
![UART Transmitter Finite State Machine](tx_fsm.png)
<br>
Figure 3: Finite State Machine for the UART transmitter.

The UART transmitter is controlled by a Finite State Machine (FSM) consisting of four states: IDLE, START_BIT, DATA_BITS, and STOP_BIT. The FSM controls the sequence in which outgoing serial data is processed. At any point in the FSM a reset signal will revert the state to IDLE. The FSM states are descibed as follows:

1. IDLE: This is the default state of the FSM. The transmitter waits for a start signal. Upon recieving the signal, the FSM transitions to the START_BIT state.

2. START_BIT: The transmitter sets the serial output to logic low to indicate the start of a transmission. The FSM then transitions to the DATA_BITS state at the end of the baud rate clock period.

3. DATA_BITS: The transmitter writes each outgoing data bits sequentially to the serial output. Once all the data bits have been shifted out, the FSM transitions to the STOP_BIT state.

4. STOP_BIT: The transmitter sets the serial output to logic high to indicate the end of a transmission. The FSM then transitions back to the IDLE state.