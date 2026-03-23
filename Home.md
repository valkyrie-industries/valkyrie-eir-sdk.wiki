# <img width="25" height="25" alt="eir bands logo" src="https://github.com/user-attachments/assets/f0800263-de92-4787-b501-95b1c25ca6dd" /> **Valkyrie EIR SDK**

## What is the EIR SDK?

The EIR SDK is a collection of APIs for the Unity Engine that enable any developer to send commands to the eir bands. 
The eir bands are an innovative haptic wearable device which connects via Bluetooth Low Energy (BLE) to any application that uses EIR SDK. This connection can then be used to apply electro-muscular stimulation (EMS) onto the user in response to events in the application.

> [!TIP]
> [Latest Release](https://github.com/valkyrie-industries/valkyrie-eir-sdk/releases)

> [!IMPORTANT]
> EIR SDK is currently only available in the Unity Engine and only available for Android deployments. 

> [!IMPORTANT]
There is a pre-release available that allows eir band usage on Windows without Unity or Android, find more details in the [Using EIR_BLE_WIN page](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Using-EIR_BLE_WIN)

## Core Requirements

* Unity 6 or later
* Android SDK 31 (Android 12) or later.
* Unity Android Module.

## Overview of the SDK

![EIR SDK image](https://github.com/user-attachments/assets/c0f59e9f-b128-4a87-b72b-be21f92fdced)

EIR SDK consists of five namespaces and a platform dependent plugin:
* EIR - Manager code
* EIR.Interaction - Translate physical interactions in (mostly in XR) into haptic signals
* EIR.Haptics - Haptic signal control and creation
* EIR.Bluetooth - Control communication with the eir bands
* EIR.Utilities - Utilities for the other namespaces, including configuration
* BLE Plugin - Plugin that relays commands and data from the EIR SDK to the Operating System's bluetooth API and vice versa

Interaction, Haptics and Bluetooth can be disabled according to user preference. Interaction is disabled by default.

## How do I deploy this to my Unity project?

Check the [Project Setup Guide](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Project-setup-guide) for full details.

## Where can I find a detailed API reference?

Follow [this link.](https://valkyrie-industries.github.io/valkyrie-eir-sdk/index.html)