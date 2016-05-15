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


### When *not* to set `emissiveName`

You should only set `emissiveName` if you want your controller to directly drive an emissive.

Sometimes, you don't.  For example, you may have a controller whose output you want to send not to an *emissive*, but rather, directed to the input of *another controller*.

In that case, you wouldn't set `emissiveName` on this controller.  Only the controller at the "end of the line" that actually drives the emissive would set an emissiveName.

See the example section at the end of this page to observe this principle in action.

(Why it's important *not* to set emissiveName in this case: **You should never have two different controllers on the same part which both specify the same `emissiveName`.**  They'll both try to control the same object and will end up arm-wrestling over it, which is almost certainly not what you want.)


### Setting `controllerName`

The `controllerName` field on your controller uniquely identifies it, in the same way that the `emissiveName` uniquely identifies an emissive.  It's used by other controllers that want to use this controller as input.

However, you don't always need to set it.

First, you don't need to set it if no other controllers are using it for input. The most common case is if your controller is directly driving an emissive (i.e. you've set `emissiveName` on it). If nobody's trying to find you, then you don't need a name.

Second, even if another controller *is* using this one for input, you don't *necessarily* need to specify a `controllerName`. The other controller can simply refer to this controller by its class (e.g. "ModuleToggleLED" or whatever), rather than requiring a unique name.

The only case where you actually *need* to specify a `controllerName` is if another controller is using this one for input, ***and*** there is *more than one* controller of this type on the part. Then you need a `controllerName` in order to tell them apart.

For example, if you consider the [config for the BL-01 indicator light](/KSPSnark/IndicatorLights/blob/master/files/Parts/indicatorLightSmall/indicatorLightSmall.cfg):

* This part allows the user to customize the "on" color (which it uses a [ModuleCustomColoredEmissive](/KSPSnark/IndicatorLights/wiki/Controller-Reference#modulecustomcoloredemissive) to do), and also to customize the "off" color (for which it uses another ModuleCustomColoredEmissive).
* Neither of those controllers directly drives an emissive. Instead, they're used as input by other controllers.
* Therefore, to tell them apart, they need to set `controllerName`.  One of them uses the name "activeColorSource", and the other uses the name "inactiveColorSource".


---
## Choosing a controller type

IndicatorLights includes a variety of controllers to do all sorts of things. Decide what functionality you want, then pick the controller type that will let you do that.

Note that most controllers are designed to be very simple, and just do one thing. This is quite deliberate: it's to maximize flexibility by allowing you to wire together multiple controllers in sequence, like Lego blocks, so that you can build complex behaviors out of simple pieces.  Therefore, it to achieve the desired effect, you may need to break down your desired functionality into its component pieces, choose various controllers to handle those pieces, and then wire them together appropriately.  See the complex design example section below to watch this process in action.

Here's the list of controller types available as of pre-release v0.8.

* **[ModuleConverterIndicator](/KSPSnark/IndicatorLights/wiki/Controller-Reference#moduleconverterindicator):** On/off indicator showing when a resource converter is active.
* **[ModuleCrewIndicator](/KSPSnark/IndicatorLights/wiki/Controller-Reference#modulecrewindicator):** On/off indicator showing when a crew slot is occupied. Color indicates profession of occupant.
* **[ModuleCustomBlink](/KSPSnark/IndicatorLights/wiki/Controller-Reference#modulecustomblink):** Blinking animation with editor UI that allows the player to customize the behavior.
* **[ModuleCustomColoredEmissive](/KSPSnark/IndicatorLights/wiki/Controller-Reference#modulecustomcoloredemissive):** A simple constant color, with editor UI that allows the player to pick the color via UI sliders.
* **[ModuleDockingCrossfeedIndicator](/KSPSnark/IndicatorLights/wiki/Controller-Reference#moduledockingcrossfeedindicator):** A bi-state indicator that shows whether a docking port's fuel crossfeed is enabled or not.
* **[ModuleDockingStateIndicator](/KSPSnark/IndicatorLights/wiki/Controller-Reference#moduledockingstateindicator):**  An indicator that shows when a docking port's docking field is engaged.
* **[ModuleReactionWheelIndicator](/KSPSnark/IndicatorLights/wiki/Controller-Reference#modulereactionwheelindicator):** Shows the status of a reaction wheel: its mode, whether it's turned on, whether it has electricity.
* **[ModuleResourceIndicator](/KSPSnark/IndicatorLights/wiki/Controller-Reference#moduleresourceindicator):** A color-coded indicator that shows how full a resource container is.
* **[ModuleToggleLED](/KSPSnark/IndicatorLights/wiki/Controller-Reference#moduletoggleled):** An on/off toggle that the player can activate via right-click menu or action group.

(Note that the above list is growing as IndicatorLights expands.  If you can't find the controller type that you need in this list, please post in the [IndicatorLights forum thread](http://forum.kerbalspaceprogram.com/index.php?/topic/137806-112-indicatorlights-v08-small-convenient-informative/) to ask about it! Feature requests are welcome.)

### Helper modules

In addition to the actual ModuleEmissiveController classes listed above, there are some utility "helper" modules which aren't actual controllers themselves, but are helpful when used in conjuction with certain controllers.  These include:

* **[ModuleCrewIndicatorToggle](/KSPSnark/IndicatorLights/wiki/Controller-Reference#modulecrewindicatortoggle):** An input toggle with UI and action groups, useful for toggling sets of crew indicators on/off at once.
* **[ModuleIndicatorToggle](/KSPSnark/IndicatorLights/wiki/Controller-Reference#moduleindicatortoggle):** A general-purpose input toggle with UI and action groups, useful as a control input for other controllers.

---
## Case study: Connecting controllers to get complex behaviors

Let's take a look at a couple of the parts that come with IndicatorLights, to see how we can hook up a bunch of simple controllers to get the complex behavior that we want.

### Example 1:  The BL-01 Indicator Light
TODO


### Example 2:  Adding indicators to a docking port
TODO