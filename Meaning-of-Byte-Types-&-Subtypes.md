# Types
These are the types of message the PowerLinc Modem will output   
   
## IM -> Host Commands 
| Byte | Meaning                           |
|------|-----------------------------------|
| 0x15 | Modem Not Ready                   |
| 0x50 | Standard Message Received         |
| 0x51 | Extended Message Received         |
| 0x52 | X10 Received                      |
| 0x53 | All Linking Completed             |
| 0x54 | Button Event Report               |
| 0x55 | User Reset Detected               |
| 0x56 | All Link Cleanup Failure Report   |
| 0x57 | All Link Record Response          |
| 0x58 | All Link Cleanup Status Report    |
   
## Host -> IM Commands
| Byte | Meaning                           |
|------|-----------------------------------|
| 0x60 | Get IM Info                       |
| 0x61 | Send All Link Command             |
| 0x62 | Send Insteon Message              |
| 0x63 | Send X10                          |
| 0x64 | Start All Linking                 |
| 0x65 | Cancel All Linking                |
| 0x66 | Set Host Device Category          |
| 0x67 | Reset IM                          |
| 0x68 | Set ACK Message Byte              |
| 0x69 | Get First All Link Record         |
| 0x6A | Get Next All Link Record          |
| 0x6B | Set IM Configuration              |
| 0x6C | Get All Link Record for Sender    |
| 0x6D | LED On                            |
| 0x6E | LED Off                           |
| 0x6F | Manage All Link Record            |
| 0x70 | Set NAK Message Byte              |
| 0x71 | Set ACK Message Two Bytes         |
| 0x72 | RF Sleep                          |
| 0x73 | Get IM Configuration              |

# Subtypes (0x50 & 0x51)
| Byte | Meaning                                |
|------|----------------------------------------|
| 0x00 | Direct Message                         |
| 0x01 | ACK of Direct Message                  |
| 0x05 | NAK of Direct Message                  |
|      |                                        |
| 0x04 | Broadcast Message                      |
| 0x06 | Group Broadcast Message                |
| 0x02 | Group Cleanup Direct Message           |
| 0x07 | NAK of Group Cleanup Direct Message    |
| 0x03 | ACK of Group Cleanup Direct Message    |

# IM Button Events (0x54)
These packets are sent when a button on the modem is pressed.

## Set Button
| Byte | Meaning                        |
|------|--------------------------------|
| 0x02 | Set Button Tapped              |
| 0x03 | Set Button Held                |
| 0x04 | Set Button Released After Hold |
|      |                                |
| 0x12 | Button 2 Tapped                |
| 0x13 | Button 2 Held                  |
| 0x14 | Button 2 Released After Hold   |
|      |                                |
| 0x22 | Button 3 Tapped                |
| 0x23 | Button 3 Held                  |
| 0x24 | Button 3 Released After Hold   |