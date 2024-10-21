## What is the eir SDK?

The eir SDK is a collection of APIs for the Unity Engine designed to make your experience controlling the eir Bands easy. eir Bands are an innovative haptic wearable device which connects via Bluetooth Low Energy (BLE) to any application that uses eir SDK and applies current or electro-muscular stimulation (EMS) onto the user in response to events in the application.

## Core Requirements

* Unity 2022.3 or later.
* Android SDK 31 (Android 12) or later.
* Unity Android Module.

## Overview of the SDK

![eir SDK image](https://github.com/user-attachments/assets/c0f59e9f-b128-4a87-b72b-be21f92fdced)

The eir SDK is a codebase that allows developers to control eir bands via their own applications. It is currently entirely based within the Unity Engine. Any Unity-based android experience can communicate to eir bands using this SDK 

eir SDK consists of 4 Namespaces:
* EIR - Manager code
* EIR.Interaction - Physical interactions in XR
* EIR.Haptics - Muscle haptic and muscle stimulation signal control
* EIR.Bluetooth - Communication control
* BLE Plugin - Plugin that relays commands and data from the Operating System Bluetooth to the eir SDK and vice versa

## How do I deploy this to my Unity project?

Check the [Project Setup Guide](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Project-setup-guide) for full details.

## Where can I find a detailed API reference?

Follow [this link.](https://valkyrie-industries.github.io/valkyrie-eir-sdk/index.html)