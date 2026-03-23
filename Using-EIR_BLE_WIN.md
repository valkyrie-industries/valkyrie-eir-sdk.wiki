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



