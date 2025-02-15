# *Welcome to the S.BUS-UART-decoder-FPGA wiki!*

## Packet format

uart baud rate 100,000 (not any of the standard baud rates)

each uart frame has the config 8E2:

	1 start bit
	8 data bits
	1 even parity bit
	2 stop bits

25 uart frames in one packet of sbus:
	
	1 * startbyte = 11110000b (0xF0) for data read

	22 * data byte - 16 RC channels 11 bits each (data ranges 0 - 2047) of the information of the channelX, 
	which set the width of the pulse of Pulse-width modulation (PWM) in microseconds encoded on 22 bytes
		data1-22 = [ch1, 11bit][ch2, 11bit] .... [ch16, 11bit]
		channel 1 uses 8 bits from data1 and 3 bits from data2
		channel 2 uses last 5 bits from data2 and 6 bits from data3 etc.

	1 * flag byte - contains 2 data channels(channel 17 & 18 ), with  failsafe flag, and frame_lost flag
		bit7 = ch17 = digital channel (0x80)
		bit6 = ch18 = digital channel (0x40)
		bit5 = Frame lost (0x20)
		bit4 = failsafe activated (0x10)
		bit3 = n/a
		bit2 = n/a
		bit1 = n/a
		bit0 = n/a

	1 * endbyte = 00000000b - 0x00 to indicate an end to the message

Suppose each byte is composed of 8 bits with IDs as follows [7 6 5 4 3 2 1 0] where bit 0 is the least significant bit transmitted first.
The 16 channels are each presented with 11 bits. The bits that cannot fit inside the byte will be concatenated at the least significant bits of the next bytes.

Each SBUS message is 25 bytes long and takes 3 ms to be transmitted. 
A Futaba transceiver in analogue mode will send a message every 14 ms (for the analogy mode), and in high speed mode, every 7 ms (for digital). 
The FrSKY transceivers generally send a message every 10 ms.
All s.bus signals, as in all Futaba products, are inverted.

## Links
[SBUS Protocol](https://uwarg-docs.atlassian.net/wiki/spaces/ZP/pages/2238283817/SBUS+Protocol)\
[Futaba S.Bus](https://rc-master.ucoz.ru/publ/10-1-0-26)\
[Reefwing SBUS](https://github.com/Reefwing-Software/Reefwing-SBUS)
