# henglong-RC-Tank-Protocol
henglong RC Tank Protocol
HengLong RC Tank Protocol
Receiver Version v7.0
Receiver Chip XN297LBW
Tank Model Leopard 2A6

Receiver Initialization Sequence:
After power-on, the main control chip configures the XN297LBW with the following command sequence:

    25 01 // Write to register 5, value 01

    FC 00 // Execute command CE_FSPI_OFF

    20 8F // Write to register 0, value 8F

    E2 00 // Execute command FLUSH_RX (Clear Receive Buffer)

    E1 00 // Execute command FLUSH_TX (Clear Transmit Buffer)

    27 70 // Write to register 7, value 70

    FD 00 // Execute command CE_FSPI_ON

Channel Scanning and Data Reception Readiness:
After initialization, the main control chip performs the following operations:

    Sends the 07 0E command to read the status of register 7, checking for received data.

    Repeats this read at 1-microsecond intervals before the transmitter is powered on.

    If no data is received after approximately 40 consecutive reads, it switches the communication channel. The channels cycle through the following four frequencies: 01, 1B, 2E, 3E.

    Note: Sometimes, even after 40 reads without data, the program also executes the 10 instruction to read the value of register 0 (the return value is usually FD). However, the value of register 0 is rewritten to 8F after each channel switch. Therefore, the program merely reads the value without performing any related operation based on it.

Data Transmission Establishment:
When the transmitter is powered on and a data link is established:

    Upon successful data reception, reading register 07 will return 40.

        Example: 07 40 // Data received

    Then the 61 command is issued to read the actual data packet.

Data Packet Structure:
The data read from the four channels has the same content format. Example packet:
16 10 03 0A 8E 03 01 F1 01 B7 00 00 00 00 00 7C 7E 00 00 00 46 40

    Byte 1: 16 -> Total packet length (22 bytes). Always fixed.

    Bytes 2-5: 10 03 0A 8E -> Fixed values/preamble.

    Byte 6: 03 -> Packet sequence number / Channel identifier. Channel 01 corresponds to 00, 1B to 01, 2E to 02, 3E to 03.

    Byte 7: 01 -> Fixed value.

    Byte 8: F1 -> Cycles between F0, F1, F2. Since there are 4 channels, this value can appear on any channel.

    Byte 9: 01 -> Fixed value.

    Byte 10: B7 -> Random value, appears randomly between B3 and B8.

    Byte 11: 00 -> Hull forward/backward speed.

    Byte 12: 00 -> Hull turning speed.

    Byte 13: 00 -> Gun barrel elevation/depression speed.

    Byte 14: 00 -> Turret rotation speed.

    Byte 15: 00 -> Axis activity bitmask. Indicates which control axes are active:

        01: Turret counterclockwise

        02: Turret clockwise

        10: Hull counterclockwise

        20: Hull clockwise

        40: Hull forward

        80: Hull backward

        04: Gun barrel down

        08: Gun barrel up

    Bytes 16-17: 7C 7E -> Fixed values.

    Bytes 18-20: 00 00 00 -> Button press bitmask.

        20 00 00: Top-left button

        10 00 00: Top-right button

        00 20 00: Volume button

        00 40 00: Smoke button

        80 00 00: FN1 button

        00 80 00: FN2 button

        40 00 00: Start/Engine button

    Byte 21: 46 -> Random number.

    Byte 22: 40 -> Checksum. Sum of bytes 11 through 21.




    

SPI Communication Log Excerpts (Translation of Timestamps and Data):

    2.451500 ms, 103.210000 μs, MISO transfers, FC 00

    2.558500 ms, 181.780000 μs, MISO transfers, E1 00

    2.744070 ms, 102.170000 μs, MISO transfers, E2 00

    2.850030 ms, 103.770000 μs, MISO transfers, 27 70

    3.193080 ms, 102.160000 μs, MISO transfers, 25 01

    3.310180 ms, 103.200000 μs, MISO transfers, FC 00

    3.419970 ms, 103.190000 μs, MISO transfers, 20 8F

    3.529740 ms, 170.270000 μs, MISO transfers, E2 00

    3.703800 ms, 102.170000 μs, MISO transfers, E1 00

    12.448710 ms, 103.200000 μs, MISO transfers, FC 00

    10.796330 ms, 1.631570 ms, MISO transfers, 61 16 10 03 0A 8E 00 01 F2 01 B5 00 00 00 00 00 7C 7E 00 00 00 8C 86 // Data packet received on channel 00 (01)

    10.666900 ms, 103.360000 μs, MISO transfers, 07 40 // Register 7 read indicates data received

    ... (Multiple 07 0E reads while scanning)

    19.706010 ms, 103.380000 μs, MISO transfers, 07 40 // Data received

    19.835460 ms, 1.643520 ms, MISO transfers, 61 16 10 03 0A 8E 01 01 F0 01 B4 00 00 00 00 00 7C 7E 00 00 00 00 FA // Data packet received on channel 01 (1B)

    ... (Sequence repeats for channels 2E and 3E, showing channel hopping and data reception)

    57.553730 ms, 103.730000 μs, MISO transfers, 25 1B // Switching to channel 1B

    ... (Dozens of 07 0E reads)

    103.527310 ms, 103.730000 μs, MISO transfers, 25 2E // Switching to channel 2E

    ... (Dozens of 07 0E reads)
