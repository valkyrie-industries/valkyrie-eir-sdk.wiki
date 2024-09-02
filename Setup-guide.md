## How do I deploy this to my Unity project?

In Unity, go to Window -> Package Manager -> Top left corner plus -> Add package from Git url. In the textbox, paste this link:

https://github.com/valkyrie-industries/valkyrie-eir-sdk.git

This will install the package into your editor. In the Samples section of the package, in the Package Manager you can also find examples you can import.

Before starting with the SDK you will want to use the Valkyrie Tools button on the top toolbar to focus on and generate an EIR config which will allow use of eir SDK components.

Enable "Custom Main Manifest" on the Android Player Settings.

## How do I start using eir SDK?

Use the EIRManager prefab found in the Examples or just create an empty game object and put the EIRManager component on it. Ensure that all of the EIR SDK parts you intend to use are ticked on EIR Manager.

That's it! Now you can send any EIR related commands to EIRManager by using "EIRManager.instance".