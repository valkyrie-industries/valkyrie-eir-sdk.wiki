## What is the eir SDK?

The eir SDK is a collection of APIs for the Unity Engine designed to make your experience controlling the eir Bands easy. In case you don't know, eir Bands is an innovative haptic wearable device which connects via Bluetooth Low Energy (BLE) to any application and applies current or electro-muscular stimulation (EMS) onto the user in response to the application.

## Overview of the SDK

![eir sdk structure 2](https://github.com/user-attachments/assets/6394e8b7-20f0-4960-a32f-72812cbec478)

All of these namespaces are conveniently wrapped up under EIRManager which initialises and communicates to each of them.

## Requirements

Unity 2022.3 or later.
Android SDK 31 (Android 12) or later.
Unity Android Module.

## How do I deploy this to my Unity project?

In Unity, go to Window -> Package Manager -> Top left corner plus -> Add package from Git url. In the textbox, paste this link:

https://github.com/valkyrie-industries/valkyrie-eir-sdk.git

This will install the package into your editor. In the Samples section of the package, in the Package Manager you can also find examples you can import.

Before starting with the SDK you will want to use the Valkyrie Tools button on the top toolbar to focus on and generate an EIR config which will allow use of eir SDK components.

Enable "Custom Main Manifest" on the Android Player Settings.

You can find a full setup guide [here](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Setup-guide)