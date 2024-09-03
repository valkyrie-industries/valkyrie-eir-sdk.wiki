# Overview

The Haptics Namespace primarily converts all intensities provided to it into a single function (ran once per frame) which is then sent to the Bluetooth Namespace. The Haptics Namespace also handles the alteration of calibration and Haptic Presets.

# Calibration

The calibration is the levels within which the intensities sent will be clamped. Calibration is represented by two numbers, the minimum and maximum possible limits the device will operate between. These limits are between 0 and 255. The minimum limit will be the smallest amount of current the eir Bands will deliver while active whereas the maximum limit will be the largest amount of current that will be delivered while the eir Bands are active.

Intensities sent through HapticsManager are delivered as a float between 0 and 1. This float is then mapped to the user's calibration where the minimum will be 0 and the maximum will be 1. For example, if a user's calibration limits are minimum 0 and maximum 100 and an intensity of 0.5 is submitted, the actual output to the device will be 50.

The HapticsManager provides several functions for tweaking calibration using an index. The index represents a selection of two limits that makes more sense to the user. Entering intensities 0-10 is recommended.

This is used to restrict what intensities the user will experience during gameplay. Users with small arms will not need anywhere need anywhere near maximum calibration and could even hurt themselves whereas users with an enhanced fat layer may need a higher calibration to experience the same effect.

# Haptic Presets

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