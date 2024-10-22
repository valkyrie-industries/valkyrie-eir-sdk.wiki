# ![Valkyrie Logo](https://github.com/valkyrie-industries/valkyrie-eir-sdk/blob/main/Documentation%20Assets~/Logo.png) **Valkyrie eir SDK project setup guide**

## How do I deploy the eir SDK to my Unity project?

1: Switch your project platform target to **Android**.

_Note: The current version of the eir SDK only supports Android devices._

2: Open the **package manager**, and select "Add package from git URL", and enter the following git link.
https://github.com/valkyrie-industries/valkyrie-eir-sdk.git

Allow Unity to complete deployment of the package.

2a: If deploying for an XR project, import the EIR Examples package under Samples. 

_Note: This is dependent on the following packages:_
_* [Unity Input System](com.unity.inputsystem): 1.9.0 or later._
_* [Universal Render Pipeline](com.unity.render-pipelines.universal): 14.0.1 or later._
_* If deploying for XR: [XR Plugin Management](com.unity.xr.management): 4.5.0 or later._

3: Navigate to **Resources > Valkyrie Config > EIRConfig** and validate that the plugin is configured to your project's needs.

* To use the EIR devices, ensure 'Enable Haptics Manager' and 'Enable BT Communcation Manager' are both checked.
* If your project is an XR project, select 'Enable Interaction Manager' to enable the SDK's XR interaction extensions.
* Select 'Output Haptic Debug' if you wish to see more verbose logging during development.
* Select the desired Bluetooth Send Frequency for your project. For XR projects, 'Every Second Frame' is recommended, for mobile devices 'Every Frame' is recommended.

4: Navigate to **Project Settings > Player > Publishing Settings**. Ensure '**Custom Main Manifest**', '**Custom Main Gradle Template**' and '**Custom Gradle Properties Template**' are checked. This allows the SDK to merge the requisite properties to enable Bluetooth communication.

5: Navigate to **Project Settings > Player > Other Settings**. Set '**Minimum API Level**' to **API level 32**. This is required to leverage the Bluetooth permissions required by the SDK.

5a: If deploying for an XR project, import the XR Plugin Management package, check 'Initialize XR on Startup', and enable the Plug-in provider for your target device.

## How do I use the sample package?

In the Samples section of the package, in the Package Manager you can also find examples you can import. Press import and the examples will be imported into your project. Before attempting to use the examples, it is suggested you read the [overview](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Examples-Namespace-and-Scenes) and ensure your EIR Config is set up as described above.

XR Interaction toolkit should be installed as a dependency with the main eir SDK package. In the Samples section of the XR Interaction Toolkit in the Package Manager, import the "Starter Assets" sample.

Add the EIR Connection and Calibration Example and EIR Examples scenes to your build settings, with Connection and Calibration being scene 0.

## How do I start using eir SDK?

Use the EIRManager prefab found in the Examples or just create an empty game object and put the EIRManager component on it. Ensure that all of the EIR SDK parts you intend to use are ticked on EIR Config.

That's it! Now you can send any EIR related commands to EIRManager by using "EIRManager.Instance". Check out the EIR Examples sample package for examples.