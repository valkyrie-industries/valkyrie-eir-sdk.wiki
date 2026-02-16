# ![Valkyrie Logo](https://github.com/valkyrie-industries/valkyrie-eir-sdk/blob/main/Documentation%20Assets~/Logo.png) **Valkyrie eir SDK**

## What is the eir SDK?

The eir SDK is a collection of APIs for the Unity Engine that enable any developer to send commands to the eir bands. 
The eir bands are an innovative haptic wearable device which connects via Bluetooth Low Energy (BLE) to any application that uses eir SDK. This connection can then be used to apply electro-muscular stimulation (EMS) onto the user in response to events in the application.

> [!TIP]
> [Latest Release v1.3.8](https://github.com/valkyrie-industries/valkyrie-eir-sdk/releases/tag/v1.3.8)

> [!IMPORTANT]
> eir SDK is currently only available in the Unity Engine and only available for Android deployments.

## Core Requirements

* Unity 2022.3 or later. _Now supports Unity 6 from eir SDK v1.1.9_.
* Android SDK 31 (Android 12) or later.
* Unity Android Module.

## Overview of the SDK

![eir SDK image](https://github.com/user-attachments/assets/c0f59e9f-b128-4a87-b72b-be21f92fdced)

eir SDK consists of five namespaces and a Java based plugin:
* EIR - Manager code
* EIR.Interaction - Translate physical interactions in XR into haptic signals
* EIR.Haptics - Signal control and creation
* EIR.Bluetooth - Controls communication with the eir bands
* EIR.Utilities - Utilities for the other namespaces, including configurations
* BLE Plugin - Plugin that relays commands and data from the Operating System Bluetooth to the eir SDK and vice versa

Any of these namespaces can be disabled according to preferences. Interaction is disabled by default

## How do I deploy this to my Unity project?

Check the [Project Setup Guide](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Project-setup-guide) for full details.

## Where can I find a detailed API reference?

Follow [this link.](https://valkyrie-industries.github.io/valkyrie-eir-sdk/index.html)