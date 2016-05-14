## Overview: How it works

All "lighting" in IndicatorLights involves manipulating the *emissive color* of a material in a model. (There's no actual light involved: none of the "lights" actually illuminates anything.  They just glow.)

At minimum, for an IndicatorLight to work, there have to be three components in the system:

* One **mesh** in the part's model, which has an emissive material.
* A **[ModuleControllableEmissive](https://github.com/KSPSnark/IndicatorLights/blob/master/src/ModuleControllableEmissive.cs)**, which holds on to a reference to the mesh, and adjusts its emissive color when told to.
* A **[ModuleEmissiveController](https://github.com/KSPSnark/IndicatorLights/blob/master/src/ModuleEmissiveController.cs)**, which is the driver that tells the ModuleEmissiveController what to do.

![diagram](http://i.imgur.com/CEfvnp3.png)

ModuleEmissiveController is an abstract class which serves as the parent of a variety of specific controller types, which do different types of control. (The various controller types are listed later on this page.)

Generally, what the controller does is:

1. Take some sort of input from the ship. Typically, a property of some other module on the part.
1. Make a decision based on that.
1. Produce an output color, which it then sends to the ModuleControllableEmissive.

The above diagram is just the simplest case. Actually, one ModuleControllableEmissive can be tied to *multiple* meshes on a part. Also, not every ModuleEmissiveController has an output that points at an emissive: it may have its output directed at another controller instead, which takes it as an input and does something with it.

(TODO: more to write...)

