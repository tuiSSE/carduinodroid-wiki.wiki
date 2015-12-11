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
There are version numbers 0-7 supported by this protocol.
The version field spans from b6:b4. 
The actual Version is 2.
The length field contains the number of DataBytes. There are 0-15 DataBytes possible.
The length field spans from b3:b0. 
The current length of DataBlock to the Arduino is 3, to the Android App 8.

| Bit   | b7  | b6  | b5  | b4  | b3  | b2  | b1  | b0  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- |
|       | 0   | v2  | v1  | v0  | l3  | l2  | l1  | l0  |

### DataBlock
There are Length n bytes of data in a frame. 
The sender needs to make sure a data byte does not contain a Start byte 0x10.

| Bit   | b7  | b6  | b5  | b4  | b3  | b2  | b1  | b0  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- |
|       | d7  | d6  | d5  | d4  | d3  | d2  | d1  | d0  |

### Check
The check byte is calculated by the sender and checked by a receiver.
To get the value of the check byte every byte sent in this frame is xored. 
Bit 7 is the even parity of bits b6 to b0 of the check value.

c6:0 = Start XOR Value+Length XOR Data1 XOR ... XOR DataN
p0   = even parity of Check c6:c0

| Bit   | b7  | b6  | b5  | b4  | b3  | b2  | b1  | b0  |
| ----- | --- | --- | --- | --- | --- | --- | --- | --- |
|       | p0  | c6  | c5  | c3  | c3  | c2  | c1  | c0  |

## DataBlock: Android App -> Arduino

Format of the Datablock in bytes:

| speed | steer | status |
| ----- | ----- | ------ |

| DataBlock | range        | b7        | b6  | b5  | b4  | b3  | b2  | b1  | b0  |
| -----     | -----        | ---:      | --: | --: | --: | --: | --: | --: | --: |
| speed     | -127:127     | d7 = sign | d6  | d5  | d4  | d3  | d2  | d1  | d0  |
| steer     | -127:127     | d7 = sign | d6  | d5  | d4  | d3  | d2  | d1  | d0  |
| status    | 1: on; 0 off | 0         | _r6_  | d5  | d4  | _r3_  | _r2_  | d1  | d0  |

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

| #    | name | value | description |
| ---  | ---  | ----- | ----------- |
| _b7_ |                 | 0 | always 0 |
| _r6_ |                 | r | reserved |
| d5   | failsafeStop    | 1 | carduinodroid **stops** after it does not receive serial frames |
|      | failsafeStop    | 0 | carduinodroid repeats its last command even if there are no new commands incomming (**unsafe**) |
| d4   | resetAccCurrent | 1 | **resets** the accumulated current counter |
|      | resetAccCurrent | 0 | accumulates the current |
| _r3_ |                 | r | reserved |
| _r2_ |                 | r | reserved |
| d1   | frontLight      | 1 | turn **ON** front light |
|      | frontLight      | 0 | turn **OFF** front light |
| d0   | statusLED       | 1 | turn **ON** status LED |
|      | statusLED       | 0 | turn **OFF** status LED |
