## What's this page?

This is a comprehensive listing of all controller and helper modules supported by IndicatorLights, intended for modders.

Please see [Setting up a ModuleEmissiveController](/KSPSnark/IndicatorLights/wiki/Setting-up-a-ModuleEmissiveController) for an overview of how to use them.

Note that all controllers have `controllerName` and `emissiveName` properties (see discussion on the above-linked page), so those aren't listed here.

---

## ModuleConverterIndicator
* **What it does:**
    * Simple on/off indicator showing when a resource converter is active.
* **Things that use it:**
    * [fuel cells](https://raw.githubusercontent.com/KSPSnark/IndicatorLights/master/screenshots/fuel%20cell.png)
    * [ISRU](https://raw.githubusercontent.com/KSPSnark/IndicatorLights/master/screenshots/isru.png)
* **Requirements:**
    * Must be on a part that has at least one BaseConverter (e.g. ModuleResourceConverter) on it.
* **Fields:**
    * `converterName`:  Required. The converter which this module takes its control input from. Must exactly match the `ConverterName` property on the converter that it's tracking. (Needed because there may be more than one converter on the part, such as with the ISRU unit.)
    * `activeColor`:  Optional. A [ColorSource string](/KSPSnark/IndicatorLights/wiki/ColorSource-syntax) specifying the color to display when the converter is active. If omitted, defaults to `$ToggleLED`.
* **[Example usage](/KSPSnark/IndicatorLights/blob/master/files/Parts/fuelCells/FuelCellIndicator.cfg#L20-L24)**
* [Source code](/KSPSnark/IndicatorLights/blob/master/src/ModuleConverterIndicator.cs)


---
## ModuleCrewIndicator
On/off indicator showing when a crew slot is occupied. Color indicates profession of occupant.


---
## ModuleCrewIndicatorToggle
An input toggle with UI and action groups, useful for toggling sets of crew indicators on/off at once.



---
## ModuleCustomBlink
Blinking animation with editor UI that allows the player to customize the behavior.


---
## ModuleCustomColoredEmissive
A simple constant color, with editor UI that allows the player to pick the color via UI sliders.


---
## ModuleDockingCrossfeedIndicator
A bi-state indicator that shows whether a docking port's fuel crossfeed is enabled or not.


---
## ModuleDockingStateIndicator
An indicator that shows when a docking port's docking field is engaged.


---
## ModuleIndicatorToggle
A general-purpose input toggle with UI and action groups, useful as a control input for other controllers.


---
## ModuleReactionWheelIndicator
Shows the status of a reaction wheel: its mode, whether it's turned on, whether it has electricity.



---
## ModuleResourceIndicator
A color-coded indicator that shows how full a resource container is.


---
## ModuleToggleLED
An on/off toggle that the player can activate via right-click menu or action group.
