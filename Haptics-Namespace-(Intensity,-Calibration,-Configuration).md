# Overview

The Haptics Namespace is primarily driven by HapticManager, accessible via EIRManager.Instance.Haptics.

HapticManager gathers all intensities provided to it by AddHapticIntensity in a single frame and compresses them into a single signal which is then sent to EIRBluetoothBridge in the Bluetooth Namespace. 

The HapticManager also handles the alteration of the user's calibration and device configuration as well as managing HapticPresets and HapticPresetRunners.

# Intensity

Intensity is a percentage measurement of the current calibration, applied as a float between 0 and 1. So 0.5 intensity is half of the current calibration. Multiple instances of intensity sent in the same frame to the same eir band will stack additively. So two intensities of 0.5 and 0.6 will form a combined intensity of 1.1 which is then clamped to 1. Intensities sent through HapticsManager.AddHapticIntensity are delivered as a float between 0 and 1.

# Calibration

The calibration is the levels within which the intensities sent will be clamped. Calibration is represented by two numbers, the minimum and maximum limits. These limits are between 0 and 255. The minimum limit will be the smallest amount of current the eir bands will deliver while active whereas the maximum limit will be the largest amount of current that will be delivered while the eir bands are active. 

When HapticManager reaches the end of a frame, the intensities captured via AddHapticIntensity are summed then mapped to the user's calibration where the minimum will be 0 and the maximum will be 1. For example, if a user's calibration limits are minimum 0 and maximum 100 and an intensity of 0.5 is submitted, the actual output to the device will be 50 (out of 255). The limits and intensities gathered per frame are classed by eir band. E.G lowerLimits[0], upperLimits[0] and intensities[0] all correspond to the same device.

For simplicity of a user, the calibration is split into a configurable 10 or 20 levels, with each of them converted to its own unique set of minimum/maximum values. The HapticsManager provides several functions for tweaking calibration using an index. The index represents a selection of two limits that makes more sense to the user.

This is used to restrict what intensities the user will experience during their use of the software. Users with small arms will not need anywhere near maximum calibration whereas users with an enhanced fat layer may need a higher calibration to experience the same effect. The same could be said of eir bands on each part of the body. eir bands on the legs will need significantly higher calibration than eir bands on wrists for example.

# Configuration

The eir Bands have two fields for configuration: Pulse width and frequency. Frequency affects how many pulses are emitted over the course of a second. Pulse Width affects the width of the pulses that are sent. Altering these will change the way the EMS _feels_. In the EIR Examples Sample Package, configurations are used to provide recoil for guns and many other interesting feelings. Using HapticManager.GenerateConfigSignal and then sending any intensity signal (most easily through EIRManager.SendZeroes), it is possible to change these variables on the eir bands. For safety reasons, it is not possible to go below 10hz frequency or below 30uS pulse width.

The default device configuration is 100 frequency, 100 pulse width.

It should be noted that pulse width is stored as a multiple of 5 so 20 pulse width sent to the device becomes 100.

# Haptic Presets

## What is a Haptic Preset?

A Haptic Preset is the simplest way of operating EIR without using any sort of XR interaction. Using Haptic Presets you can apply a fixed amount of EMS over a period of time. You can also change the intensity multiplier of a given preset to alter the output frame by frame. Haptic Presets are run by HapticPresetRunners, a component that is spawned by HapticManager. 

A Haptic Preset is made up of several Haptic Segments. Each segment has 2 points within it and a length, each point being between 0 and 1. While running, the HapticPresetRunner will interpolate between these points while running. Several Haptic Segments can be run in sequence to create a graph of intensity over time.

## How do I use a Haptic Preset Runner?

Using HapticPreset.CreateDefaultPreset you can create a few presets with some basic patterns. You can also create a new HapticPreset and fill in the HapticSegments either yourself or by using HapticPreset.CreateDefaultSegment.

You can create a new HapticPresetRunner with a provided preset by calling EIRManager.Instance.Haptics.CreateHapticPresetRunner and including your preset. Unless you set it to loop, the HapticPresetRunner will run the sequence and then stop, destroying itself.

Some example use cases could be:
* Running a preset once when hit with a projectile
* Running a looping HapticPresetRunner sine wave whenever your character picks up an energy weapon
* Running a HapticPresetRunner with a looping Maximum preset and adjusting the intensity multiplier depending on your character's proximity to an object

Intensities are added together at the end of each frame. Make sure you are not running multiple HapticPresetRunners unintentionally as they will all have their intensities added together every frame. HapticPresetRunners can run simultaneously but the amount of intensity that will be sent will always be capped at 1. E.G 2 runners running 0.5 for 5 seconds starting at the same time will result in an output intensity of 1 for 5 seconds.