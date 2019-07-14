== 6850 ACIA (UART) Interface ==

* 115,200 baud default

=== Status/Data Address Select ===

* PAR bit 0 (PAR0) is the status/data line
* PAR0 = 0 is status/control register
* PAR1 = 1 is data register

==== Status Register Bits ====

* d0 = RDRF - Receiver Data Register Full
** 1 = Receive data is in data register
** 0 = No data in the receive data register
* d1 = TDRE - Transmit Data Register Empty
** 1 = Ready to send data out the serial port
** 0 = Transmit Data Register is fulled
* d2 = DCD - Data Carrier Detect
** 0 = Carrier from the modem is present
** 1 = No carrier from the modem
* d3 = CTS - Clear to Send  (not connected on most FPGA cards)
** 0 = Modem is ready for data to be sent
** 1 = Modem is not ready for data to be sent
* d4 = FE - Framing Error
* 1 = Received data had a framing error
* 0 = Received data did not have a framing error
* d5 = ROV - Receiver Overrun
* 1 = One or more characters in the data stream were lost
* 0 = No overrun occurred
* d6 = PE - Parity Error
* 1 = Receive parity error occurred
* 0 = No receive parity error
* d7 = IRQ - Interrupt Request
* 1 = Interrupt present
* 0 = Interrupt was not present
