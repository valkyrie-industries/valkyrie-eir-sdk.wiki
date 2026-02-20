<img width="25" height="25" alt="eir bands logo" src="https://github.com/user-attachments/assets/f0800263-de92-4787-b501-95b1c25ca6dd" /> **EIR SDK project setup guide**

## How do I deploy the eir SDK to my Unity project?

1: Switch your project platform target to **Android**.

_Note: The current version of the eir SDK only supports Android devices._

2: Open the **package manager**, and select "Add package from git URL", and enter the following git link.
https://github.com/valkyrie-industries/valkyrie-eir-sdk.git

Allow Unity to complete deployment of the package.

2a: If deploying for an XR project, import the EIR Examples package under Samples. 

_Note: This is dependent on the following packages:_
* _[Unity Input System](com.unity.inputsystem): 1.9.0 or later._
* _[Universal Render Pipeline](com.unity.render-pipelines.universal): 14.0.1 or later._
* _If deploying for XR: [XR Plugin Management](com.unity.xr.management): 4.5.0 or later._

3: Navigate to **Resources > Valkyrie Config > EIRConfig** and validate that the plugin is configured to your project's needs.

* To use the EIR devices, ensure 'Enable Haptics Manager' and 'Enable BT Communcation Manager' are both checked.
* If your project is an XR project, select 'Enable Interaction Manager' to enable the SDK's XR interaction extensions.
* If your project is an XR project, switch the Deployment Type to XR
* Under 'Build Targeting', select 'XR' or 'Mobile' depending on your target platform. 
* Select 'Output Haptic Debug' if you wish to see more verbose logging during development.
* Select the desired Bluetooth Send Frequency for your project. For XR projects, 'Every Second Frame' is recommended, for mobile devices 'Every Frame' is recommended.

4: Navigate to **Project Settings > Player > Publishing Settings**. Ensure '**Custom Main Manifest**', '**Custom Main Gradle Template**' and '**Custom Gradle Properties Template**' are checked. This allows the SDK to merge the requisite properties to enable Bluetooth communication.

> [!WARNING]
> Newer Unity versions have made changes to the manifest system. If you experience issues, copying the manifest file from Packages/com.valkyrieindustries.eirsdk/Runtime/Plugins/Android into Assets/Plugins/Android can help. If you do this, ensure that you also change PlayerSettings -> Application Entry Point to Activity, not Game.
> If this is set up incorrectly you may see issues with:
> * Gradle errors on build
> * Crashes on Bluetooth connection 
> * Being unable to run the resulting APK after it's installed.

5: Navigate to **Project Settings > Player > Other Settings**. Set '**Minimum API Level**' to **API level 32**. This is required to leverage the Bluetooth permissions required by the SDK.

5a: If deploying for an XR project, import the XR Plugin Management package, check 'Initialize XR on Startup', and enable the Plug-in provider for your target device.

6: Set the optional EIR Device Properties required for your project:<br>
   a: 'Use Duodecimal Indexing for Haptic Calibration': Specifies the calibration can be set in steps of 0-19 (20 steps). If unselected, calibration will be set in steps of 0-10 (11 steps).<br>
   b: 'Allow EMS Threshold for Calibration to exceed 0': If selected, the minimum stimulation level whilst outputting at a specified calibration will be non-zero. When unselected, the stimulation level always bottom out at zero.<br>
   c: 'Increase maximum Pulse Width to 300': Allows the eir device Pulse Width to exceed the default value of 255.<br>
   d: 'Overheat Warning Threshold': EirBluetoothBridge will invoke a static event notifying if the connected eir devices exceed the specified threshold (°C).<br>

## How do I use the sample package?

1: Follow the steps outlined under 'How do I deploy the eir SDK to my Unity project'. The example scenes are built for XR and Android, so follow the steps required for XR, except before building switch the platform on EIRConfig to the desired platform.

2: Familiarise yourself with the documentation steps outlined under [Examples Namespace and Scenes](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Examples-Namespace-and-Scenes).

3: Install the requisite dependencies. These are:

* _[Unity Input System](com.unity.inputsystem): 1.9.0 or later._
* _[Universal Render Pipeline](com.unity.render-pipelines.universal): 14.0.1 or later._
* _If deploying for XR: [XR Plugin Management](com.unity.xr.management): 4.5.0 or later._

4: Navigate to **Window > TextMeshPro > Import TMP Essential Resources**.

_Note: If skipped, text will fail to render on buttons in the scene, but the example will still function._

5: Open the **package manager**, navigate to the **XR Interaction Toolkit** package, select **Samples** and import the **Starter Assets** package.

_Note: If skipped, the application will not receive headset position and rotation data, and the camera position and rotation will not update._

6: Open the **package manager**, navigate to the **Valkyrie EIR SDK** package, select **Samples** and import the **EIR Examples** package.

7: Add the following scenes to the project's **Build Settings**:
* EIR Connection and Calibration Example _at index 0._
* EIR Examples _at index 1._
* Haptic Example _at index 2._ 

8: Build and deploy the APK to a device with Bluetooth support.

## How do I start using eir SDK?

Use the EIRManager prefab found in the Examples or just create an empty game object and put the EIRManager component on it. Ensure that all of the EIR SDK parts you intend to use are ticked on EIR Config.

That's it! Now you can send any EIR related commands to EIRManager by using "EIRManager.Instance". Check out the EIR Examples sample package for examples.