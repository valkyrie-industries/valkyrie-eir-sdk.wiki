## What is EIR_BLE_WIN

EIR_BLE_WIN is a Windows DLL that allows communication with the eir bands. Any program that can use DLLs will be able to use it.
This allows circumventing the Android and Unity requirement that the rest of the EIR SDK.

> [!IMPORTANT]
Currently, EIR_BLE_WIN is in active development and lacks most of the functionality from the rest of EIR SDK. 
EIR_BLE_WIN allows communication to the devices but will not give any helper functions beyond this. Looking at the diagram below, you will only have access to the OS Specific BLE plugin
![EIR SDK image](https://github.com/user-attachments/assets/c0f59e9f-b128-4a87-b72b-be21f92fdced)

## Requirements

EIR_BLE_WIN has been tested on Windows 11 but should in theory work on Windows 10 as well.
EIR_BLE_WIN requires that your machine has BLE (Bluetooth Low Energy) compatibility.

## How to use EIR_BLE_WIN

Essentially, you will need to load the DLL into your custom program and then call the necessary functions to the eir bands. For this you will need to have an understanding of the data the device expects as well as control over the pace that packets are sent from your program to the bands.

## Functions

public void SetCallbacks(DelegateLog logCb, DelegateData dataCb, DelegateConnectionStatus conCb, OnScanResultsCallback scanCb, DelegateData presetCb) - Set the callbacks that the DLL will use when certain circumstances are met. These delegates are set out below:
DelegateLog(string message);
DelegateData(IntPtr data, int length);
DelegateConnectionStatus(int status);
OnScanResultsCallback(IntPtr resultsPtr, int count);

public void Scan() - Begin a scan of all BLE advertising devices by name. If the name matches the device filter set on Allowed Device Types in eir config, it will be returned by calling the OnScanResultsCallback from SetCallbacks. At present, EIR_BLE_WIN will immediately initiate a connection with the first found device, though this behaviour is expected to change.

public void WriteBytesToDevice(sbyte[] data, int length) - Write the given bytes to the device. IMPORTANT: Writing to the device requires understanding the format of writing intensity or configuration to the device. See HapticManager.CreateMultiChannelHapticSignalFromIntensities for more information.

public void Disconnect() - Disconnect from the connected device

public IntPtr GetFirmware() - Returns a pointer to an unmanaged string that represents the firmware version of the connected device.

public IntPtr GetHardware() - Returns a pointer to an unmanaged string that represents the hardware version of the connected device.

## On Device Preset Functions (ODP)

public void SendPreset(sbyte[] data, int length) - Send a HapticPreset to the device to run it on device using the On Device Presets (ODP) system. IMPORTANT: Using the ODP system requires structuring a HapticPreset using functions that are not included in EIR_BLE_WIN. Check HapticManager.GenerateHapticPresetSignal for the required structure.

public void PollPresetStatus() - Request information on the currently running On Device Preset. The information retrieved will be sent back via the DelegateData from SetCallbacks. 
The results from the callback can be interpreted as such: 
Byte 0: Progress through the currently playing ODP loop as a percentage E.G 0 - beginning of a loop, 255 - end of a loop
Bytes 1- 4: Whether band A,B,C,D are running a preset currently 0 for no, 1 for yes

## EIR_BLE_WIN Initiated Callbacks

DelegateConnectionStatus(int status) - This is called when the connection state of the device changes. The status value corresponds to the ConnectionStates enum in EIR.Bluetooth.