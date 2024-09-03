# Why aren't my eir Bands connecting in editor?

Due to the way the BLE plugin works, we can currently only connect to the eir Bands while in an android APK.

# The connect button isn't working in the EIR Connection and Calibration Example?

This will be the case if not all of the SDK is enabled via EIR Config.

# The EIR Manager instance is null?

Make sure "Auto Initialise" is ticked on EIR Config and ensure an instance of the EIRManager MonoBehaviour is present in the scene.

