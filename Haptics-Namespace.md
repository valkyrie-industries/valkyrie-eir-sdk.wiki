What is a Haptic Preset?
A Haptic Preset is the bread and butter of operating EIR without using any sort of physical interaction. Using a Haptic Presets you can apply a dynamic amount of EMS over a period of time. You can also change the intensity multiplier of a given preset to alter the output frame by frame. Haptic Presets are run by HapticPresetRunners, a component that is spawned by HapticManager.

A Haptic Preset is made up of several Haptic Segments. Each segment has 2 points within it and a length, each point being between 0 and 1. While running, the HapticPresetRunner will interpolate between these points while running. Several Haptic Segments can be run in sequence to create a graph of intensity over time.

How do I use a Haptic Preset Runner?
Using HapticPreset.CreateDefaultPreset you can create a few presets with some basic patterns. You can also create a new HapticPreset and fill in the HapticSegments either yourself or by using HapticPreset.CreateDefaultSegment.

You can create a new HapticPresetRunner with a provided preset by calling EIRManager.Instance.Haptics.CreateHapticPresetRunner and including your preset. Unless you set it to loop, the HapticPresetRunner will run the sequence and then stop, destroying itself.

Some example use cases could be:

- Running a preset once when hit with a projectile
- Running a looping HapticPresetRunner sine wave whenever your character picks up an energy weapon
- Running a HapticPresetRunner with a looping Maximum preset and adjusting the intensity multiplier depending on your character's proximity to an object

Intensities are added together at the end of each frame. Make sure you are not running multiple HapticPresetRunners unintentionally as they will all have their intensities added together every frame. HapticPresetRunners can run simultaneously but the amount of intensity that will be sent will always be capped at 1. E.G 2 runners running 0.5 for 5 seconds starting at the same time will result in an output intensity of 1 for 5 seconds.

