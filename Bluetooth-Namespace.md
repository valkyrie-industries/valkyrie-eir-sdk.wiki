# Overview

The Bluetooth Namespace is primarily used for communication with the eir bands. Bluetooth Namespace functions receive all intensity information collected by HapticManager from EIRManager, and then pass this information to the EIR_BLE plugin. It also sends configuration information to the eir bands.

# What is sent and retrieved from the eir Bands?

For adjusting intensity and changing the current configuration, we write a single signal to the eir Bands. This is handled automatically after every frame or every second frame or every third frame depending on your EIRConfig settings.

When receiving an intensity signal, the levels of current emitted from the eir Bands will change. The eir Bands will continue to emit current until either they are told to emit no intensity by an intensity signal or they Bluetooth disconnect from their controlling device.

When receiving a config signal, the levels are not changed but the internal configuration of the device is altered.

At an interval set in EIRConfig, the device will send Vitals information back to EIRBluetoothBridge where it then sends messages to its registered handlers. This is how battery information is retrieved.

> [!NOTE]
> If the eir band devices are plugged in, they will automatically terminate the connection. The SDK will attempt to reconnect before notifying of a disconnection.
