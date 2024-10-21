# Overview

The Haptics Namespace gathers all intensities provided to it by AddHapticIntensity in a single frame and compresses them into a single signal which is then sent to EIRBluetoothBridge in the Bluetooth Namespace. 

The Haptics Namespace also handles the alteration of the user's calibration and device configuration as well as managing HapticPresets and HapticPresetRunners.

# Calibration

The calibration is the levels within which the intensities sent will be clamped. Calibration is represented by two numbers, the minimum and maximum possible limits the device will operate between. These limits are between 0 and 255. The minimum limit will be the smallest amount of current the eir bands will deliver while active whereas the maximum limit will be the largest amount of current that will be delivered while the eir bands are active. For simplicity of a user, the calibration is split into 20 levels, each of them is converted to its own unique set of minimum/maximum values.

Intensities sent through HapticsManager are delivered as a float between 0 and 1 at the end of the current frame. This float is then mapped to the user's calibration where the minimum will be 0 and the maximum will be 1. For example, if a user's calibration limits are minimum 0 and maximum 100 and an intensity of 0.5 is submitted, the actual output to the device will be 50. The limits and intensities gathered per frame are classed by eir Band. E.G lowerLimits[0], upperLimits[0] and intensities[0] all correspond to the same device.

The HapticsManager provides several functions for tweaking calibration using an index. The index represents a selection of two limits that makes more sense to the user. Entering intensities 0-10 is recommended.

This is used to restrict what intensities the user will experience during their use of the software. Users with small arms will not need anywhere near maximum calibration whereas users with an enhanced fat layer may need a higher calibration to experience the same effect.

# Configuration

The eir Bands have two fields for configuration: Pulse width and frequency. Frequency affects how many pulses are emitted over the course of a second. Pulse Width affects the width of the pulses that are sent. Altering these will change the way the EMS _feels_. In the EIR Examples Sample Package, configurations are used to provide recoil for guns and many other interesting feelings. Using [GenerateConfigSignal](https://valkyrie-industries.github.io/valkyrie-eir-sdk/db/de2/class_valkyrie_1_1_e_i_r_1_1_haptics_1_1_haptic_manager.html#ac9528bf05df50ad7fc5eeff0107e3e18) and then [SendConfigSignal](https://valkyrie-industries.github.io/valkyrie-eir-sdk/d6/d10/class_valkyrie_1_1_e_i_r_1_1_bluetooth_1_1_eir_bluetooth_bridge.html#a883ac2115781bcb812cdbf2a078af6db) from the EIR Bluetooth Namespace, it is possible to change these variables on the eir Bands. For safety reasons, it is not possible to go below 30hz frequency or below 30uS pulse width.

The default device configuration is 0 gain, 100 frequency, 100 pulse width.

Note that despite there being an option to configure the gain on the device, this is not functional and will be removed in a coming update. Altering the gain on the device does nothing even if you do change it.

# Haptic Presets

## What is a Haptic Preset?

A Haptic Preset is the simplest way of operating EIR without using any sort of XR interaction. Using Haptic Presets you can apply a fixed amount of EMS over a period of time. You can also change the intensity multiplier of a given preset to alter the output frame by frame. Haptic Presets are run by HapticPresetRunners, a component that is spawned by HapticManager. 

A Haptic Preset is made up of several Haptic Segments. Each segment has 2 points within it and a length, each point being between 0 and 1. While running, the HapticPresetRunner will interpolate between these points while running. Several Haptic Segments can be run in sequence to create a graph of intensity over time.

## How do I use a Haptic Preset Runner?

Using HapticPreset.CreateDefaultPreset you can create a few presets with some basic patterns. You can also create a new HapticPreset and fill in the HapticSegments either yourself or by using HapticPreset.CreateDefaultSegment.

You can create a new HapticPresetRunner with a provided preset by calling [EIRManager.Instance.Haptics.CreateHapticPresetRunner](https://valkyrie-industries.github.io/valkyrie-eir-sdk/db/de2/class_valkyrie_1_1_e_i_r_1_1_haptics_1_1_haptic_manager.html#a0a5e040dc26f8a156155019721c81d68) and including your preset. Unless you set it to loop, the HapticPresetRunner will run the sequence and then stop, destroying itself.

Some example use cases could be:
* Running a preset once when hit with a projectile
* Running a looping HapticPresetRunner sine wave whenever your character picks up an energy weapon
* Running a HapticPresetRunner with a looping Maximum preset and adjusting the intensity multiplier depending on your character's proximity to an object

Intensities are added together at the end of each frame. Make sure you are not running multiple HapticPresetRunners as they will all have their intensities added together every frame. HapticPresetRunners can run simultaneously but the amount of intensity that will be sent will always be capped at 1. E.G 2 runners running 0.5 for 5 seconds starting at the same time will result in an output intensity of 1 for 5 seconds.