| function | PEAK | VECTOR | KVASER | ETAS |
| -- | -- | -- | -- | -- |
| INIT LIB | x | xlOpenDriver | canInitializeLibrary | x |
| SCAN | CAN_GetValue | xlGetDriverConfig | canGetNumberOfChannels<br /> canGetChannelData | OCI_FindCANController |
| INIT PORT | CAN_Initialize(FD) | xlOpenPort | canOpenChannel | OCI_CreateCANControllerVersion |
| CAN-FD PARAM | ↑ | xlCanFdSetConfiguration | canSetBusParams<br /> canBusOn | OCI_OpenCANController |
| Tx | CAN_Write(FD) | xlCanTransmit(Ex) | canWrite | OCI_WriteCANData(Ex) |
| Rx(msg) | CAN_Read(FD) | xlCanReceive | canRead | OCI_ReadCANData(Ex) |
| Rx(callback) | CAN_SetValue | x | x | OCI_CreateCANRxQueue |
| Buffer | CAN_Reset | xlCanFlushTransmitQueue<br /> xlFlushReceiveQueue | canFlushTransmitQueue<br /> canFlushReceiveQueue | OCI_ResetQueue |
| OFF | CAN_Uninitialize | xlCloseDriver | canBusOff<br /> canClose | OCI_DestoryCANController |
