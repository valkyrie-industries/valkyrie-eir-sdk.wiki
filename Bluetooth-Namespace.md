# Overview

The primary class for the operation of the Bluetooth Namespace is EIRBluetoothBridge. Almost every major bluetooth function can be reached through here. Use EIRManager.Instance.Bluetooth to access the active instance of EIRBluetoothBridge.

The Bluetooth Namespace is primarily used for communication with the eir bands. EIRBluetoothBridge functions receive all intensity information collected by HapticManager from EIRManager, and then pass this information to the EIR_BLE plugin. It also sends configuration information to the eir bands.

# Controlling the eir bands

For adjusting intensity and changing the current configuration, we write to the eir bands. This is handled automatically after every first, second or third frame depending on your EIRConfig settings.

When receiving an intensity signal, the levels of current emitted from the eir bands will change. The eir bands will continue to emit current at the sent intensity level until one of 3 scenarios occur:

* A) The eir bands are sent a new intensity signal. They will change to the new intensity level
* B) The eir bands become disconnected from the Bluetooth of the controlling device for any reason. They will turn to their disconnected state
* C) The eir bands receive no signal from the controlling device for 3 continuous seconds. They will remain connected but will not emit current until receiving another signal.

When receiving a config signal, the output current levels are not changed but the internal configuration of the device is altered. This means you can change the frequency or pulse width of the output while the devices are being used.

At an interval set in EIRConfig, the device will send Vitals information back to EIRBluetoothBridge and where it then sends messages through IEIRBluetooth to its registered handlers. This is how battery information is retrieved.

> [!NOTE]
> If the eir band devices are plugged in, they will automatically terminate the connection. The SDK will attempt to reconnect before notifying of a disconnection.
