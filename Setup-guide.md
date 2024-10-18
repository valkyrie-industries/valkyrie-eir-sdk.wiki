## How do I deploy the eir SDK to my Unity project?

In Unity, go to Window -> Package Manager -> Top left corner plus -> Add package from Git url. In the textbox, paste this link:

https://github.com/valkyrie-industries/valkyrie-eir-sdk.git

This will install the package into your editor. In the Samples section of the package, in the Package Manager you can also find examples you can import.

**Before starting with the SDK you will want to use the Valkyrie Tools button on the top toolbar to focus on and generate an EIR config which will allow use of eir SDK components. Tick each box under EIR Manager you want to include. If you don't know what to include, include them all. 
Also ensure your Device Filter (on EIR Config) is set to "Valkyrie".**

Enable "Custom Main Manifest", "Custom Main Gradle Template" and "Custom Gradle Properties Template" in Project Settings -> Player -> Android -> Publishing. While you're in the Player section, go to Other Settings and make sure your Minimum API Level is set to Android 12.0 (API Level 32). These will ensure that everything is set up correctly while building for Quest 2.

In your Project Settings, go to XR Plugin management and press the button that will download the XR Plugin Selector package. After this is finished installing, go to the Android section and enable Initialize XR on Startup and tick the box labelled Oculus.

## How do I use the sample package?

On EIR Config ensure you have enabled each toggle under EIR Manager and added "Valkyrie" to your Device Filter.

In the Samples section of the package, in the Package Manager you can also find examples you can import. Press import and the examples will be imported into your project. Before attempting to use the examples, it is suggested you read the [overview](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Examples-Namespace-and-Scenes) and ensure your EIR Config is set up as described above.

XR Interaction toolkit should be installed as a dependency with the main eir SDK package. In the Samples section of the XR Interaction Toolkit in the Package Manager, import the "Starter Assets" sample.

Add the EIR Connection and Calibration Example and EIR Examples scenes to your build settings, with Connection and Calibration being scene 0.

## How do I start using eir SDK?

Use the EIRManager prefab found in the Examples or just create an empty game object and put the EIRManager component on it. Ensure that all of the EIR SDK parts you intend to use are ticked on EIR Config.

That's it! Now you can send any EIR related commands to EIRManager by using "EIRManager.instance". Check out the EIR Examples sample package for examples.