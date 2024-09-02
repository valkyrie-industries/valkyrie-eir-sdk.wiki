# Overview

The examples namespace and scenes contains 2 scenes which have example cases for eir Band usage. It's an optional sample that can be installed by installing the EIR Examples package via the package manager.

The two scenes that are included are EIR Connection and Calibration Example and EIR Examples. 

NOTE THAT THESE SCENES WILL NOT WORK WITHOUT FIRST DOWNLOADING XR INTERACTION TOOLKIT AND DOWNLOADING THE SAMPLE PACKAGE "Starter assets"

## EIR Connection and Calibration Example

EIR Connection and Calibration Example has all the components required for connecting to EIR using bluetooth as well as calibrating and testing your applied calibration.

In the scene is a singular panel with:
* Battery indicators which will function when connected to eir Bands.
* A standard Unity button with an AutoConnection component which will connect to the nearest eir Bands.
* A toggle which will globally enable or disable EMS output from the eir Bands.
* Buttons for adjusting and calibrating to a comfortable level.
* A button which will transfer you to EIR Examples after calibrating. Your eir connection will be maintained but you will need to put EIR Examples into your build settings

## EIR Examples

EIR Examples is a diverse scene with many different potential EIR applications as well as a lot of sample scripts. You can move around using the Left Stick on your XR Device and teleport by pointing at the yellow rings on the ground and pulling the trigger.

Please note that EIR Examples can't be used with eir Bands until you go through the EIR Calibration and Connection Example scene.

The sections are:
* Presets and configurations - Here you can run various Haptic Presets to see what the eir Bands are capable of. These Haptic Presets use configurations to alter the feeling that the eir Bands provide. You can also tweak the configuration or calibration yourself.
* Guns and other weapons - Here you can test various weapons against moving targets. These use configurations to alter the feeling that the eir Bands provide, making them feel more like recoil and giving them extra kick.
* Weights - Grab the weights and lift them. These weights use KinematicGrabInteractables to give you the feeling of weight as you hold them.
* Cable Machine - Pull the cables and feel the intensity increase as you pull the cables further from their mounts
* Climbing Wall - Use these with the grip buttons to pull yourself up while feeling the eir Bands apply weight to your arms.
