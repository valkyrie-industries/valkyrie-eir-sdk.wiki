# Upgrade Guides

During some updates to the EIR SDK, you may find that compilation errors occur. This page can help root out some of those issues. 
If you require a firmware upgrade, please email support@valkyrie-vr.com

## v1.3.8

> [!IMPORTANT]  
> Requires eir band firmware version: 1.0.6-2602 and after. 

This version of the EIR SDK supports 4 different eirs simultaneously. All previously BodyPart specific commands are now sent by Band, so Band A is blue, Band B is purple, Band C is red, Band D is green. BodyPart is now an Interaction exclusive enum.


## v1.0.1

> [!IMPORTANT]  
> Requires eir band firmware version: 1.0.0-2412 and after

- [EirManager](https://valkyrie-industries.github.io/valkyrie-eir-sdk/d8/d90/class_valkyrie_1_1_e_i_r_1_1_e_i_r_manager.html): EirManager.Communication has been renamed to EirManager.EirBluetooth.

- [IEirBluetooth](https://valkyrie-industries.github.io/valkyrie-eir-sdk/dc/d21/interface_valkyrie_1_1_e_i_r_1_1_bluetooth_1_1_i_eir_bluetooth.html): Interface now has an extra function, OnUpdateVotages(double[] outputVoltages)

> [!NOTE]
> OnUpdateVoltage displays the last voltage output calculated by EIR_BLE plugin version 1.7 and later. This is calculated from the last successfully written intensity bytes.

> [!WARNING]
> If the new SDK is used with eir bands with a firmware version older than specified, the connection will not complete. Newer firmware has an authentication phase that is not present on older firmware versions.