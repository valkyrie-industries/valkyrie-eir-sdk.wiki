# Overview

The examples namespace and scenes contains 3 scenes which have example cases for eir band usage. It's an optional sample that can be installed by installing the EIR Examples sample package via the Unity Package Manager. The Examples scenes are (currently) designed to be used in VR only, with the exception of Haptic Example which will also work on Android.

# Requirements
* VR Headset or other XR Device
* XR Interaction Toolkit 3.0.6
* Unity Input System 1.9.0
* Universal Rendering Pipeline 14.0.11 (although this only affects materials that can be replaced quite easily)

Please find full setup instructions [here](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Project-setup-guide).


# Scenes

The three scenes that are included are "EIR Connection and Calibration Example", "EIR Examples" and "Haptic Example". 

## EIR Connection and Calibration Example

EIR Connection and Calibration Example has all the components required for connecting to the eir bands using Bluetooth as well as calibrating and testing your applied calibration.

In the scene is a singular panel with:
* Battery indicators which will function when connected to eir bands.
* A standard Unity button with a SimpleConnection component which will connect to the nearest eir bands.
* A toggle which will globally enable or disable EMS output from the eir bands.
* Buttons for adjusting and calibrating to a comfortable level.
* A button which will transfer you to EIR Examples after calibrating. Your eir connection will be maintained but you will need to put EIR Examples into your build settings

## EIR Examples

EIR Examples is a diverse scene with many different potential EIR applications as well as a lot of sample scripts. You can move around using the Left Stick on your VR Headset or XR Device and teleport by pointing at the yellow rings on the ground and pulling the trigger on the pointing hand. You can also use the Right Stick to snap turn.

Please note that EIR Examples can't be used with eir Bands until you go through the EIR Calibration and Connection Example scene.

The sections are (from right to left):
* Presets and configurations - Here you can run various Haptic Presets to see what the eir Bands are capable of. These Haptic Presets use configurations to alter the feeling that the eir Bands provide. You can also tweak the configuration or calibration yourself.
* Guns and other weapons - Here you can test various weapons against moving targets. These use configurations and HapticPresets to alter the feeling that the eir Bands provide, making them feel more like recoil and giving them extra kick.
* Weights - Grab the weights using the grip buttons and lift them. These weights use KinematicGrabInteractables to give you the feeling of weight as you hold them.
* Cable Machine - Pull the cables and feel the intensity increase as you pull the cables further from their mounts
* Climbing Wall - Use these with the grip buttons to pull yourself up while feeling the eir Bands apply weight to your arms.
* Punching bag and bubbles - These objects demonstrate the usage of Interactables. The punching bag will apply EMS when hit and the bubbles begin a preset on the hand that hit them.

### Haptic Example

This is simply the completed version of the tutorial listed [here](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Starter-Project). It contains a simple explanation, two buttons to activate simple EMS and pie indicators to show the result.
