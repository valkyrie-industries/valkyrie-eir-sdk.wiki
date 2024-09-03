# Overview

The Bluetooth Namespace is primarily used for communication with the eir Bands. It is passed all intensity information by HapticManager which it will then pass to the EIR_BLE plugin to be transmitted. For the majority of your eir Band usage the default system of passing intensities should suffice.

# What is the "configuration"?

The eir Bands have three parameters known as Pulse Width and Frequency and Gain that can be modified to form a Configuration. Gain currently does not function but Pulse Width and Frequency relate to the biphasic waveform that forms the current that the eir Bands output. Configuring these can make the eir Bands feel different. Examples are available in the EIR Examples Sample.

The default configuration is 0 gain, 100 frequency, 100 pulse width.

In order to configure the device, call the function Communication.SendConfigSignal. For example:
EIRManager.Instance.Communication.SendConfigSignal(EIRManager.Instance.Haptics.GenerateConfigSignal(gain, frequency, pulseWidth));

# What is sent to the eir Bands?

There are two commands sent to the eir Bands. One is to set the intensity for a given moment. The other is to set the configuration.