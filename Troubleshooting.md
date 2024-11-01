### Why aren't my eir Bands connecting in editor?

Due to the way the BLE plugin works, we can currently only connect to the eir Bands whilst the application is deployed in an Android APK. There are debug indicators for the amount of EMS output for the editor in the EIR Examples sample. Please build in order to test with real EMS.

### The connect button isn't working in the EIR Connection and Calibration Example scene? (XR Projects only)

This will be the case if not all of the SDK is enabled via EIR Config. Ensure Haptics, Communication and Interaction managers are enabled.

### The connection in the EIR Connection and Calibration Example isn't working?

Ensure the Device Filter on EIR Config is set to "Valkyrie". Without this, the eir SDK will attempt to connect to any device in range and thus will either fail to connect or attempt to pair with an invalid device.

### The EIR Manager instance is null?

Check "Auto Initialise" is ticked on EIR Config, or a script in your scene references EIRManager and directly calls Initialise. The EIRManager component must be present in your scene.

### The battery indication is only showing for the right eir device. 

Ensure the second device is connected and showing a solid blue. Then wait for a few seconds for the next device vitals read cycle, as the first cycle may only return vitals data for the right (master) device.

### My EIR devices are showing solid red.

A solid red light indicates low battery. Please charge your devices.

### Interactions are not working correctly in XR. Or the targets are not being hit.

Ensure 'Enable Interaction Manager' is enabled on EIR Config.

### My devices aren't outputting EMS/FES whilst plugged in charging.

This is by design, eir devices do not output EMS/FES when plugged in to an external power supply for safety reasons.

### The camera in the Examples scene will not update position and rotation.

Open the _package manager_, navigate to the **XR Interaction Toolkit** package, select **Samples** and import the **Starter Assets package**. Reload the scene.

### My application cannot connect via bluetooth.

Check to ensure 'Custom Main Manifest', 'Custom Main Gradle Template' and 'Custom Gradle Properties Template' are all enabled under player settings as per the documentation.
Check to ensure requisite appliction permissions were not denied by the user and marked 'don't ask again'.

### EIR Bluetooth Bridge is reporting the wrong connection state.

Check your application flow has not initialised EIR Manager twice. Your script could be accessing a duplicate, dead instance of EIR Bluetooth Bridge. Any script which calls "EIRManager.Initialise()" should be prefixed with "if (!EIRManager.Initialised)".