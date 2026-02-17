# Overview
The EIR Interaction Namespace takes interactions with objects in VR and passes the force information to EIR Haptics. When lifting a weight while using EIR, the Interaction script on that weight will be recording force and producing a feeling of weight.

## Major Classes
InteractionManager is the main class of the Interaction namespace. It holds references to all InteractingBodyParts as well as combining received forces into a single intensity per eir Band. This is then sent to HapticManager in the form of Intensity.

InteractingBodyPart is a class which is attached to the limbs of the user. While in VR, these classes are generally attached to the in application objects that represent the user’s left and right hands. InteractingBodyPart holds information about what the limb represents, the velocity of the limb and whether or not it is currently interacting with any other object. This information is read by any Interactable that the InteractingBodyPart touches and is then used to provide a force which is then transmitted to the InteractionManager.

Interactable is a base class that is inherited from in order to create unique interactions between InteractingBodyParts and other objects. By overriding the Interacting function, the child class can alter what force is provided using the Apply Force function. For example, KinematicGrabInteractable contains a large switch statement which provides varying forces depending on which is selected. Some of these are related to the Interactable’s position in 3D space whereas others depend on the user’s calculated elbow position. All of these Interactable child classes are contained within the Valkyrie.EIR.Interaction.Interactables namespace.
