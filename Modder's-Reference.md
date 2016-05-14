## Overview: How it works

All "lighting" in IndicatorLights involves manipulating the *emissive color* of a material in a model. (There's no actual light involved: none of the "lights" actually illuminates anything.  They just glow.)

At minimum, for an IndicatorLight to work, there have to be three components in the system:

* A **mesh** in the part's model, which has an emissive material.
    * This might be a "native" piece of the part itself, or it could be an "extra" mesh added via ModuleManager config.
* A **[ModuleControllableEmissive](/KSPSnark/IndicatorLights/blob/master/src/ModuleControllableEmissive.cs)**, which holds on to a reference to the mesh, and adjusts its emissive color when told to.
* A **[ModuleEmissiveController](/KSPSnark/IndicatorLights/blob/master/src/ModuleEmissiveController.cs)**, which is the driver that tells the ModuleControllableEmissive what to do.

![diagram](http://i.imgur.com/wPfDzmi.png)

ModuleEmissiveController is an abstract class which serves as the parent of a variety of specific controller types, which do different types of control. (The various controller types are listed later on this page.)

Generally, what the controller does is:

1. Take some sort of input from the ship. Typically, a property of some other module on the part.
1. Make a decision based on that.
1. Produce an output color, which it then sends to the ModuleControllableEmissive.

The above diagram is just the simplest case. Actually, it's possible to get fancier:

* One ModuleControllableEmissive can trigger multiple meshes.
* One ModuleEmissiveController can direct multiple ModuleControllableEmissives.
* The output from one controller can be used as the input to another controller.
* ...or as the input to multiple controllers.
* A controller might accept multiple inputs from other controllers.

...This allows using config to set up a complex "circuit diagram" to wire together many controllers and emissives in a chain, which lets you build up arbitrarily complex behaviors:

![diagram](http://i.imgur.com/R9tdeQU.png)

In a later section of this page, we'll take a look at some of the "circuit diagrams" for the parts that come with IndicatorLights.


## So how do I add indicator lights to a part and get the behavior that I want?

1. Make sure that the part has at least one mesh on it with an emissive material (either "native" or added via ModuleManager).
1. In your config file, add a ModuleControllableEmissive that points at the mesh.
1. In your config file, add some controller type (a subclass of ModuleEmissiveController), point it at the ModuleControllableEmissive, and add any additional config settings that the particular controller class requires.

That's it!

The following pages go into detail about just how to do the above steps, with examples:

* **[Finding or adding a mesh to use](/KSPSnark/IndicatorLights/wiki/How-to-find-(or-add)-a-mesh-to-use-for-an-indicator-light)**
* **[Setting up a ModuleControllableEmissive](/KSPSnark/IndicatorLights/wiki/Setting-up-a-ModuleControllableEmissive)**
* **[Setting up a ModuleEmissiveController](/KSPSnark/IndicatorLights/wiki/Setting-up-a-ModuleEmissiveController)**


