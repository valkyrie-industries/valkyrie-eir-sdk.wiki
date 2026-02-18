# FAQ:

### How can I read the battery percentage/connection status/device information?

By calling EIRBluetoothBridge.RegisterHandler with any class that uses the IEIRBluetooth interface, each time device vitals are read the information will be transmitted through to all handlers. Read more about [DeviceVitals](https://valkyrie-industries.github.io/valkyrie-eir-sdk/de/d08/class_valkyrie_1_1_e_i_r_1_1_bluetooth_1_1_device_vitals.html#details) in the API reference.

### How do I know when the eir bands disconnect?

By calling EIRBluetoothBridge.RegisterHandler with any class that uses the IEIRBluetooth interface, each time device vitals are read the information will be transmitted through to all handlers. You can use this information to establish any individual band's connection status. For a total disconnection, OnDisconnect will be called and transmitted via IEIRBluetooth.

### How do I know when the eir bands are stimulating?

The quick answer is there's no way to know when the eir bands are stimulating or not. However, due to the fact that the eir bands will only ever stay at the stimulation that is sent last, you can reliably predict the current intensity by reading the last signal sent or the IndicatorSignal monitored on HapticManager.

The eir bands will stop stimulating after 3 seconds of receiving no messages from the connected device and will immediately stop stimulating on bluetooth disconnection.

### How can I play a simple constant haptic?

Use HapticPresets to accomplish this. Declaring a new HapticPreset and initialising it using HapticPreset.CreateDefaultPreset(PresetType.Maximum,1, LoopType.Loop) and then running it via (EIRManager.Instance.)HapticManager.CreateHapticPresetRunner(Band.bandA, preset) will cause a constant looping HapticPreset at maximum intensity to begin playing.

### How can I dynamically change the level of EMS emitted from a HapticPreset?

HapticPresetRunner has a property called IntensityMultiplier which can be dynamically changed frame by frame. For example running a maximum preset and then adjusting the multiplier down to 0.5 will give a net 0.5 intensity


# Troubleshooting:

### Why aren't my eir bands connecting in editor?

Due to the way the BLE plugin works, we can currently only connect to the eir bands whilst the application is deployed in an Android APK. There are debug indicators for the amount of EMS output for the editor in the EIR Examples sample. Please build in order to test with real EMS.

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

### My app keeps crashing with no warning

Your application likely does NOT have the correct permissions. The correct permissions should be requested by EIRManager during the initialisation process, provided your gradle settings are correct. More info on the [Project Setup Guide](https://github.com/valkyrie-industries/valkyrie-eir-sdk/wiki/Project-Setup-Guide)

### Why did my eir bands turn off?

It's possible they were on low battery and if so attempting to turn them on will make them glow red for a second. Charge and then retry.
Turning off one eir band using the physical button will also turn off all of the connected bands.
If they are just disconnected and there is no forthcoming explanation, it could be that the connected device has not sent an intensity signal in over 10 minutes.
The A (Blue) band is responsible for maintaining the connection to the other bands. If the A band loses connection or turns off, all other bands will become disconnected.





