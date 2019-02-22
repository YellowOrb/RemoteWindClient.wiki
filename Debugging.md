
# Arduino debug port
The normal debug port is configured to use the hardware serial port. We use that to communicate with the GSM modem and thus has setup another port to be used. Pin 5(reading) and 6(transmitting) are used for this. The baud rate on the serial port for debug messages is set to 19200 baud.

# Viewing debug messages
[CoolTerm](https://freeware.the-meiers.org/) is a nice terminal program to use for debugging.
