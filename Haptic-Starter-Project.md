# Project Overview

In this starter project we'll be trying out an example of eir band usage.

You must follow the [**Project Setup Guide**](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Project-Setup-Guide) to set up a project before following this guide.


## Example 1 : Simple Haptic Preset

It is **not necessary** to install the Samples Package before attempting this example. You will need the Haptics and Bluetooth Communication managers enabled via your EIRConfig (which can be found by pressing EIR Tools -> Highlight EIR Config).

It is heavily recommended you read the [**Haptics Namespace**](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Haptics-Namespace#what-is-a-haptic-preset) section on HapticPresets before beginning. 

If you are having trouble completing this project, please download the Sample Package and go to  EIR Examples\StarterProject\Haptic Example to see the finished version.

Within this example we are going to create a simple HapticPreset and then use simple key presses to make that preset trigger on either eir band.

> [!WARNING]
> Unfortunately the Unity Input system upgrade means that you need to have the legacy input system enabled in order to use Input.GetKey. Explaining how to use the newer Input system is out of the scope of this tutorial but you will find it set up correctly in the completed scene under EIR Examples\StarterProject\Haptic Example

Go to your Project window within Unity and create a new script file called "HapticExample". Also in the Project window, create a new scene. Load this new scene and create a gameobject in the Hierarchy. Attach HapticExample to the gameobject. Also add another gameobject to the scene and call this one "EIRManager". Attach the EIRManager script included with the eir SDK to it.

Within the HapticExample script, in the lines above the Start function and below the class declaration, write this:

`HapticPreset preset = HapticPreset.CreateDefaultPreset(HapticPreset.PresetType.riseWaitFall, 1);`

This will create a brand new HapticPreset and initalise it's value to be a default preset created by the function CreateDefaultPreset. CreateDefaultPreset can be used to make a variety of very simple HapticPresets that are useful for quick setup for haptics. As CreateDefaultPreset is a static function, it can be used to initialise unchanging HapticPresets when instantiating class global variables.

In this case, the PresetType specified is RiseWaitFall. All HapticPresets are made up of HapticSegments which when "played" in sequence will output a changing intensity over time. RiseWaitFall is a default preset which uses three HapticSegments. The first is a segment that goes from zero to one. The second remains at one. The third goes from one back to zero. All of this will take place over the one second we specified in the CreateDefaultPresetFunction.

<img width="558" height="371" alt="Rise wait fall png" src="https://github.com/user-attachments/assets/57c1609a-0ae1-4424-bfbe-215121a8208f" />

Now, the HapticPreset alone cannot send intensity to the eir bands. For that we will need to setup a HapticPresetRunner. On the next line, write:

`EIRManager.Instance.Haptics.CreateHapticPresetRunner(BodyPart.leftHand,preset);`

This will create a HapticPresetRunner that will then run the HapticPreset we just made on the left eir band. But there is a problem. At the moment, the update function will run many times a second. This will make a new HapticPresetRunner every frame. Although there is theoretically no limit on the amount of HapticPresetRunners you can run at once, HapticPresets take time to execute. For example, running ten HapticPresetRunners which are running a HapticPreset at an intensity of 0.1 will actually output 1 intensity to the eir bands. Running more will not add more intensity.

In this case, it will take one second to fully complete which is far longer than a frame. Instead, we should write it out like this:

`if (Input.GetKeyDown(KeyCode.A))`
     `EIRManager.Instance.Haptics.CreateHapticPresetRunner(BodyPart.leftHand,preset);`

And while we're here, also add:

`if (Input.GetKeyDown(KeyCode.D))`
     `EIRManager.Instance.Haptics.CreateHapticPresetRunner(BodyPart.rightHand,preset);`

This will make a few things function now. Upon pressing A or pressing D, a HapticPresetRunner will be created, run the HapticPreset we specified on the eir band specified and then destroy itself. Our project is complete. This is the simplest way to get quick haptics up and running for your project.

### More to do:

Using UI buttons, you can wire those same buttons up to public functions on your script in order to play them using Unity UI. This will also allow you to build the scene for Android and test with actual eir bands. In the finished version
If you have the Sample Package downloaded, you can place the PieDisplay prefab in the scene to view the output intensity levels on a pie chart.

HapticPresetRunners can also be:
* Looped
* Paused
* Told to skip to a certain time in the HapticPreset
* Have their intensity multiplied
* Stopped prematurely

HapticPresets can be manually created using a series of HapticSegments. This means you can compose your own custom haptics.



