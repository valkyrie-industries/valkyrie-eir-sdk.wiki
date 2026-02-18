# Overview

The utilities namespace provides utilities for the other name spaces to use. It also contains EIRConfig. You will not generally need to access utilities directly, but you may need use the enumerations it contains.

# EIR Config

EIR Config is the main configuration object for the EIR SDK. It can be found by going to EIR Tools -> Highlight EIRConfig or by finding Assets/Resources/Valkyrie Config/EIRConfig in your project.

### Auto Intitialise

This being true means that EIRManager will initialise itself on app start. Without this, the application will have to call EIRManager.Initialise to use EIR Functionality.

### Enable HapticsManager

This enables or disables HapticManager. It is recommended to keep this on. Using this your application could replace the HapticPreset, Calibration, Indication systems without interfering with the existing ones.

### Enable BT Communication Manager

This enables or disables EIRBluetoothBridge. It is recommended to keep this on. Using this your application could replace communication procedures with the device.

### Enable Interaction Manager

This enables or disables InteractionManager. It is recommended to keep this on, only if your project uses XR. Using this your application could replace physical interaction code.

### Build Targeting

The selection here impacts the manifest build process so it is recommended to select the correct platform

### Bluetooth Send Frequency

This defines how often we send intensity messages to the device. It is recommended to keep this at Every Frame but if a lower communication rate is desired, Every Second or Third frame is also possible.

### Connection Timeout

This defines how long the system will wait for the device to reconnect following a disconnection. Once this threshold is exceeded, disconnection events will be fired. If the device reconnects before this threshold, no disconnection will be registered.

### Output Haptic Debug

This affects the debug messages output by some scripts in the Haptics Namespace. Enabling this will allow you to see the output each frame.

### Vitals read interval

The interval in seconds after which EIRBluetoothBridge will read the DeviceVitals from the eir bands. Suggested to be 1 second.

### Use Duodecimal Indexing for Haptic Calibration

This defines whether the calibration indexes in the Haptics Namespace use a 0-10 calibration or a 0-19 calibration. Suggested to be true.

### Allow EMS Threshold for Calibration to exceed 0

This defines whether the lower limits of the calibration are set or not. If not set, every calibration will stretch from 0-(Set maximum) if not they will use (Set minimum) - (Set maximum).

### Increase maximum allowed Pulse Width to 300

This defines whether the Haptics Namespace allows 255 Pulse Width or 300 Pulse Width as the maximum.

### Overheat warning threshold (Degrees Centigrade)

This denotes the maximum temperature the device is allowed to reach before the OnDeviceOverheat is called via IEIRBluetooth and stimulation is stopped.

### Input Mode

If Both is enabled, up to 5 InteractingBodyParts can be listed on InteractionManager instead of 3. This allows usage of 2 sets of hands.

## Unused Fields

### Use OVR package for Vibrational Haptics

This currently does nothing. Will be removed in future SDK versions

### Cache Pulse Width and Frequency between application runs

This currently does nothing. Will be removed in future SDK versions

### Ignore Cached Device

This currently does nothing. Will be removed in future SDK versions

### Disable stimulation test when lowering calibration

This currently does nothing. Will be removed in future SDK versions

### Allowed Devices

This relates to support for other EMS devices. At present it should be set to eir bands and then left. Multi device support is a WIP

### Allow presets to run on device

This enables a preproc which allows access to On Device Presets or ODP. This feature is actively in development and as such should be avoided at present. When finished, this feature will allow the application to request a HapticPreset for the device to run independently of the application provided a bluetooth connection is maintained.
