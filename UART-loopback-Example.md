== Thumbnail of UART loopback example ==

* Read the status register of the ACIA (UART)
* Test receive data present bit to see if there is data in the receive buffer
* If there is receive data load the data into register rX
* Test the transmit buffer ready bit
* If the transmit buffer is full loop until transmit buffer is not full
* Send out the received data

