## What to do

To wire a ModuleEmissiveController into your part, you do the following:

1. Choose the controller type you want to use.
    * Note that ModuleEmissiveController is itself an abstract class-- you'll never see "ModuleEmissiveController" in any `.cfg` file.
    * Instead, you need to pick some specific, concrete subclass to use, depending on what functionality you want.
    * List of available classes appears below.
1. If this controller will be directly controlling a ModuleControllableEmissive, set its **`emissiveName`** field accordingly (see discussion below).
1. If any other controllers will be using this controller as input, you may want to set its **`controllerName`** field (see discussion below).
1. Set whatever additional properties the subclass may have that you've chosen.

### Setting `emissiveName`
IndicatorLights works by having a controller driving an emissive which drives a mesh:

![diagram](http://i.imgur.com/wPfDzmi.png)

The way IndicatorLights implements that arrow from "ModuleEmissiveController" to "ModuleControllableEmissive" is via the `emissiveName` property.  Every ModuleControllableEmissive has an `emissiveName`.  To point your controller at it, just set your *controller's* `emissiveName` to match the `emissive's` emissiveName.

Note that your controller will drive *all* emissives that have the same name.

(An important corollary of this: You should never have two different controllers on the same part which both specify the same `emissiveName`:  they'll both try to control the same object and will end up arm-wrestling over it, which is almost certainly not what you want.)

### When *not* to set `emissiveName`

You should only set `emissiveName` if you want your controller to directly drive an emissive.

Sometimes, you don't.  For example, you may have a controller whose output you want to send not to an *emissive*, but rather, directed to the input of *another controller*.

In that case, you wouldn't set `emissiveName` on this controller.  Only the controller at the "end of the line" that actually drives the emissive would set an emissiveName.

See the example section at the end of this page to observe this in action.

---
### Choosing a controller type