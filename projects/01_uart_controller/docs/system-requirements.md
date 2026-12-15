# System Requirements

## General Requirements
- The module shall implement a full-duplex asynchronous serial transceiver (TX and RX).
- The design shall be fully synthesizable in standard Verilog or SystemVerilog.

---

## Clocking and Reset Requirements
- The design shall operate on a single system clock domain (clk).
- The clock frequency shall be configurable via a parameter based
- The clock frequency parameter is given as an input to a pll
- The output of the pll will always be 100MHz
- The design shall use an active-low synchronous reset (i_rst).
- Upon reset, all internal state machines shall be put in their initial state.

---

## Protocol and Framing Format Requirements
- The UART frame shall consist of 1 start bit (logic 0), a default of 8 data bits (LSB first), no parity bit, and 1 stop bit (logic 1) (8N1 format).
- The data bits shall be configurable via a parameter.
- The baud rate shall be configurable via a parameter based on the baud rate.
- The receiver shall oversample the incoming rx line as a configurable parameter at 16x the target baud rate by default to accurately detect the start bit and sample data bits near their midpoint.
- The reciever shall use majority voting to determine the logic level of each bit.
- The majority voting will be takken from sample 7, 8 and 9 of each bit period.

---

## Transmitter (tx) Requirements
- The transmitter shall remain in an idle state driving tx high until a transmit start signal (tx_start) is asserted.
- When tx_start is asserted and the transmitter is idle, it shall latch the 8-bit input data (tx_data).
- The transmitter shall assert a tx_busy flag while a frame is actively being shifted out.
- The transmitter shall ignore new tx_start pulses while tx_busy is high.

---

## Receiver (rx) Requirements
- The receiver shall synchronize the asynchronous rx input through a 2-stage flip-flop synchronizer to prevent metastability.
- The receiver shall detect a falling edge on rx to initiate start-bit verification.
- If the rx line returns high before the midpoint of the start bit, the receiver shall treat it as a glitch and return to idle.
- Once a valid 8-bit byte and stop bit are received, the receiver shall output the byte on rx_data and assert a single-cycle rx_valid pulse.

---

## Error Handling Requirements
- The receiver shall assert a framing error flag (rx_frame_err) if the sampled stop bit is logic 0 instead of logic 1.
- The receiver shall assert an overrun error flag (rx_overrun_err) if a new byte completes reception before the previous byte is acknowledged or read.
- The receiver shall not allow a new byte to be received if the previous byte has not been acknowledged or read.

---

## Host Interface Requirements
- The module shall expose simple valid and busy signals for integration with other modules.
- All outputs from the UART module shall be registered to ensure clean timing closure.