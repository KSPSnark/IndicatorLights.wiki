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
* **What it does:**
    * On/off indicator showing when a crew slot is occupied.
    * Color indicates profession of occupant.
* **Things that use it:**
    * [various crewable parts](https://raw.githubusercontent.com/KSPSnark/IndicatorLights/master/screenshots/crew.png)
* **Requirements:**
    * Must be on a part that has crew capacity.
    * Indicates a particular slot, so multi-crew parts need multiple indicators.
* **Usage notes:**
    * Handy when used in conjunction with a [ModuleCrewIndicatorToggle](#modulecrewindicatortoggle) to activate/deactivate all indicators on the part at once.
    * Off by default. [Player config setting](/KSPSnark/IndicatorLights/wiki/Player-Guide#configuration) is available to make it on by default.
* **Fields:**
    * `slot`:  Required. An integer indicating which crew slot the indicator is tracking, with 0 being the first slot.
    * `toggleName`:  Optional. A string that references a toggle module (e.g. [ModuleCrewIndicatorToggle](#modulecrewindicatortoggle)) to control whether the crew indicator is on or off. If omitted, the indicator is always on.
* **[Example usage](/KSPSnark/IndicatorLights/blob/master/files/Parts/crewable/mk1pod.cfg#L46-L50)**
* [Source code](/KSPSnark/IndicatorLights/blob/master/src/ModuleCrewIndicator.cs)




---
## ModuleCrewIndicatorToggle
* **What it does:**
    * An input toggle with UI and action groups.
    * Useful for toggling sets of crew indicators on/off at once.
drive an emissive.
* **Things that use it:**
    * [various crewable parts](https://raw.githubusercontent.com/KSPSnark/IndicatorLights/master/screenshots/crew.png)
* **Usage notes:**
    * This is a "special" controller that can *only* be used as a control input to other controllers; it can't actually activate/deactivate all indicators on the part at once.
* **Fields:**
    * `toggleName`:  Required. Identifies this toggle so that other controllers can reference it.
    * `status`:  Optional. Boolean that indicates the on/off status of the toggle. Defaults to false.
* **[Example usage](/KSPSnark/IndicatorLights/blob/master/files/Parts/crewable/mk1pod.cfg#L41-L44)**
* [Source code](/KSPSnark/IndicatorLights/blob/master/src/ModuleCrewIndicatorToggle.cs)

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
