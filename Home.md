## What is the eir SDK?

The eir SDK is a collection of APIs for the Unity Engine designed to make your experience controlling the eir Bands easy. In case you don't know, eir Bands is an innovative haptic wearable device which connects via Bluetooth Low Energy (BLE) to any application and applies current or electro-muscular stimulation (EMS) onto the user in response to the application.

## Overview of the SDK
![189948389-a2d89ee9-bd32-442d-a674-f82862c6f34c](https://github.com/user-attachments/assets/2f205bfe-d6ab-4c66-96fd-83ffa5a6550d)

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

## How do I start using eir SDK?

Use the EIRManager prefab found in the Examples or just create an empty game object and put the EIRManager component on it. Ensure that all of the EIR SDK parts you intend to use are ticked on EIR Manager.

That's it! Now you can send any EIR related commands to EIRManager by using "EIRManager.instance".

## What is a Haptic Preset?

A Haptic Preset is the bread and butter of operating EIR without using any sort of physical interaction. Using a Haptic Presets you can apply a dynamic amount of EMS over a period of time. You can also change the intensity multiplier of a given preset to alter the output frame by frame. Haptic Presets are run by HapticPresetRunners, a component that is spawned by HapticManager. 

A Haptic Preset is made up of several Haptic Segments. Each segment has 2 points within it and a length, each point being between 0 and 1. While running, the HapticPresetRunner will interpolate between these points while running. Several Haptic Segments can be run in sequence to create a graph of intensity over time.

## How do I use a Haptic Preset Runner?

Using HapticPreset.CreateDefaultPreset you can create a few presets with some basic patterns. You can also create a new HapticPreset and fill in the HapticSegments either yourself or by using HapticPreset.CreateDefaultSegment.

You can create a new HapticPresetRunner with a provided preset by calling EIRManager.Instance.Haptics.CreateHapticPresetRunner and including your preset. Unless you set it to loop, the HapticPresetRunner will run the sequence and then stop, destroying itself.

Some example use cases could be:
* Running a preset once when hit with a projectile
* Running a looping HapticPresetRunner sine wave whenever your character picks up an energy weapon
* Running a HapticPresetRunner with a looping Maximum preset and adjusting the intensity multiplier depending on your character's proximity to an object

Intensities are added together at the end of each frame. Make sure you are not running multiple HapticPresetRunners as they will all have their intensities added together every frame. HapticPresetRunners can run simultaneously but the amount of intensity that will be sent will always be capped at 1. E.G 2 runners running 0.5 for 5 seconds starting at the same time will result in an output intensity of 1 for 5 seconds.

- Examples

- Troubleshooting