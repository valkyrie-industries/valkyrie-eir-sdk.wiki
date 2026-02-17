## 1.3.8
* HapticPresetRunner is known to skip segments of a HapticPreset under some conditions.

## 1.0.1

* [EirBluetoothBridge](https://valkyrie-industries.github.io/valkyrie-eir-sdk/d6/d10/class_valkyrie_1_1_e_i_r_1_1_bluetooth_1_1_eir_bluetooth_bridge.html#a64afe2187f2e9713936e519a36ef2320) GetFirmwareVersion and GetHardwareVersion will return empty is called immediately on connection as the firmware version and hardware version have not yet been read from the device.

## v0.3.7-preview
* [Bow](https://valkyrie-industries.github.io/valkyrie-eir-sdk/d7/da4/class_valkyrie_1_1_e_i_r_1_1_examples_1_1_bow.html) not functioning correctly.
* [HapticPresetRunner](https://valkyrie-industries.github.io/valkyrie-eir-sdk/df/d95/class_valkyrie_1_1_e_i_r_1_1_haptics_1_1_haptic_preset_runner.html) is skipping the current segment when paused.
* XRController is deprecated in the XR Interaction Toolkit, but currently used by [InteractingBodyPart](https://valkyrie-industries.github.io/valkyrie-eir-sdk/d7/d63/class_valkyrie_1_1_e_i_r_1_1_interaction_1_1_interacting_body_part.html).