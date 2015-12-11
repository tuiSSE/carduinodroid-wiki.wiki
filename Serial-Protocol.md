# Serial Protocol  v2

## General Description

The serial protocol defines the communication between the Arduino and the Android App. The serial communication is eigther a Bluetooth or USB connection. Transmitted are arrays of bytes with the following format:

| Start | Version+Length | DataBlock | Check |
| ----- | -------------- | --------- | ----- |
| 0x10  | 0x2n           |           |       |

## Format

The following format of bits is used: 

| Bit Value | Description |
| --------- | ----------- |
| 1 | always 1 |
| 0 | always 0 |
| r | reserved, sender should write 0 and receiver should not use it |
| s,v,l,d,c,p | value of the field |

### Start
The Start byte is byte 0x10, or -128 in decimal. All the other bytes must not be 0x10, or a new Start of Frame is detected.

| Bit   | b7  | b6  | b5  | b4  | b3  | b2  | b1  | b0  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- |
|       | 1   | 0   | 0   | 0   | 0   | 0   | 0   | 0   |

### Version+Length
The fist nibble of this byte is the version field, the second the length field.
There are Version numbers 0-14 supported by this protocol.
The actual Version is 2.
The length field contains the number of DataBytes. There are 0-15 DataBytes possible.
The current length of DataBlock to the Arduino is 3, to the Android App 8.

| Bit   | b7  | b6  | b5  | b4  | b3  | b2  | b1  | b0  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- |
|       | v   | v   | v   | v   | l   | l   | l   | l   |

### DataBlock
There are Length n bytes of data in a frame. 
The sender needs to make sure a data byte does not contain a Start byte 0x10.

| Bit   | b7  | b6  | b5  | b4  | b3  | b2  | b1  | b0  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- |
|       | d   | d   | d   | d   | d   | d   | d   | d   |

### Check
The check byte is calculated by the sender and checked by a receiver.
To get the value of the check byte every byte sent in this frame is xored. 
Bit 7 is the even parity of bits b6 to b0 of the check value.

c6:0 = Start XOR Value+Length XOR Data1 XOR ... XOR DataN
p7   = even parity of Check c6:c0

| Bit   | b7  | b6  | b5  | b4  | b3  | b2  | b1  | b0  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- |
|       | p   | c   | c   | c   | c   | c   | c   | c   |

## DataBlock: Android App -> Arduino

Format of the Datablock in bytes:

| speed | steer | status |
| ----- | ----- | ------ |

| DataBlock | range        | b7   | b6  | b5  | b4  | b3  | b2  | b1  | b0  |
| -----     | -----        | ---: | --: | --: | --: | --: | --: | --: | --: |
| speed     | -127:127     | sign | d   | d   | d   | d   | d   | d   | d   |
| steer     | -127:127     | sign | d   | d   | d   | d   | d   | d   | d   |
| status    | 1: on; 0 off | 0 | r | failsafeStop | resetAccCurrent  | r | r | frontLight | statusLED |

### speed
values are in the following range from the maximum speed:

| max backwards | backwards | stop | forward | max forwards | forbidden |
| ----- | ----- | ------ | ----- | ----- | ------ |
| -127 | -127:-1 | 0 | 1:127 | 127 | -128 |

### steer
values are in the following range from the maximum steer angle:

| max left | left | straight | right | max right | forbidden |
| ----- | ----- | ------ | ----- | ----- | ------ |
| -127 | -127:-1 | 0 | 1:127 | 127 | -128 |

### status
there are the following status bits:

| Bit | value | description |
| --- | ---   | ----------- |
| failsafeStop | 1 | carduinodroid **stops** after it does not receive serial frames |
| failsafeStop | 0 | carduinodroid repeats its last command even if there are no new commands incomming (**unsafe**) |
| resetAccCurrent | 1 | **resets** the accumulated current counter |
| resetAccCurrent | 0 | accumulates the current |
| frontLight      | 1 | turn **ON** front light |
| frontLight      | 0 | turn **OFF** front light |
| statusLED       | 1 | turn **ON** status LED |
| statusLED       | 0 | turn **OFF** status LED |

