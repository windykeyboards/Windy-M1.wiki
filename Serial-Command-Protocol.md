Being a serial device, the Windy M1 should be able to accept and respond to serial commands in a uniform manner. 

### Requirements
* Each command should be human-readable, underscore separated
* The Teensy should respond to every command, even ones it doesn't recognise

These commands need some form of unique identifier to allow the board to recognise the fact that they are actually commands. For this, each command will be prepended with `!!`. The double-bang is unique enough that it will likely not be contained in the command name. An example of querying the firmware version could be the following:

`!!firmware_version`

Commands are parsed when the newline/carriage return character is encountered. 

### Returns
* For command which don't require returns, i.e a reset command, the board should respond with a generic ASCII ACK (0x06)
* For commands which return information, the board should finish transmission with the ASCII EOT character (0x04)
* For unrecognised commands, the board should respond with the ASCII NAK character (0x15)

### Device identification
We should try be as true to existing standards as possible. When port-scanning for the board, or any other board, it should respond to the ASCII Enquiry character (ENQ, 0x05) with identifying information, i.e "windy_m1"