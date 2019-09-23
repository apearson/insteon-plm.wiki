# Packet Types  
These are the types of message the PowerLinc Modem will output   
   
## Commands Sent from an IM to the Host   
0x15: ModemNotReady   
0x50: StandardMessageReceived   
0x51: ExtendedMessageReceived   
0x52: X10Received   
0x53: AllLinkingCompleted   
0x54: ButtonEventReport   
0x55: UserResetDetected   
0x56: AllLinkCleanupFailureReport   
0x57: AllLinkRecordResponse   
0x58: AllLinkCleanupStatusReport   
   
## Commands Sent from the Host to an IM   
0x60: GetIMInfo   
0x61: SendAllLinkCommand   
0x62: SendInsteonMessage   
0x63: SendX10   
0x64: StartAllLinking   
0x65: CancelAllLinking   
0x66: SetHostDeviceCategory   
0x67: ResetIM   
0x68: SetACKMessageByte   
0x69: GetFirstAllLinkRecord   
0x6A: GetNextAllLinkRecord   
0x6B: SetIMConfiguration   
0x6C: GetAllLinkRecordForSender   
0x6D: LEDOn   
0x6E: LEDOff   
0x6F: ManageAllLinkRecord   
0x70: SetNAKMessageByte   
0x71: SetACKMessageTwoBytes   
0x72: RFSleep   
0x73: GetIMConfiguration  

# Packet Subtypes
0x00: DirectMessage   
0x01: ACKofDirectMessage   
0x02: GroupCleanupDirectMessage   
0x03: ACKofGroupCleanupDirectMessage   
0x04: BroadcastMessage   
0x05: NAKofDirectMessage   
0x06: GroupBroadcastMessage   
0x07: NAKofGroupCleanupDirectMessage   

# IM Button Event Types
## Set Button
0x02: SetButtonTapped   
0x03: SetButtonHeld   
0x04: SetButtonReleasedAfterHold   

## Button 2
0x12: Button2Tapped   
0x13: Button2Held   
0x14: Button2ReleasedAfterHold   

## Button 3
0x22: Button3Tapped   
0x23: Button3Held   
0x24: Button3ReleasedAfterHold    