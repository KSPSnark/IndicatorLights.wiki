## What's a "scalar"?

In IndicatorLights, a "scalar" is a type of object that exposes a single floating-point numeric value, which may change dynamically at run time. This can be used to control the behavior of [color sources](/KSPSnark/IndicatorLights/wiki/ColorSource-syntax) on the ship.

IndicatorLights provides a variety of scalar syntax options to allow achieving various complex effects.

### Where's the code?
See [Scalars.cs](/KSPSnark/IndicatorLights/blob/master/src/Scalars.cs) for the source code in IndicatorLights that handles the parsing of scalars.


---
## Types of scalar
The following types of scalar syntax are supported:
* [Static values](#static-values) (e.g. "3")
* [Reference](#reference) (e.g. an identifier for some scalar module on the part)
* [Parameterized](#parameterized) (e.g. "take the value of *\<some scalar module\>* and multiply by 2")

The following sections describe the syntax for each of these types of scalar.

### Special modifier:  The `-` operator
You can use a minus sign as a prefix on any legitimate scalar syntax. This is a convenient syntactic shorthand meaning "take the negative value of".

Thus, for example, if "foo" evaluates as a legitimate scalar reference, then "-foo" would be legal syntax meaning "the negative of whatever foo's scalar output value is."


---
## Static values
Statics (such as "3"), like scalars, are one of the [four data types in IndicatorLights](/KSPSnark/IndicatorLights/wiki/IndicatorLights-syntax-overview).  Since statics are a special case of scalars, this means that anywhere you can use a scalar expression, it's also possible to use a static expression.

Please see the [static syntax](/KSPSnark/IndicatorLights/wiki/Static-syntax) page for details and examples.


---
## Reference

This is a simple but powerful feature that enables using the output of scalar modules to control a color.

A "scalar module" is one that supports the `IScalar` interface.  An example of this would be [ModuleResourceLevelIndicator](/KSPSnark/IndicatorLights/wiki/Controller-Reference#moduleresourcelevelindicator), whose scalar value is a number in the range [0,1] indicating the fraction of resource available (0 = empty, 1 = full).  Please see the [controller reference](/KSPSnark/IndicatorLights/wiki/Controller-Reference) for documentation on individual controller types, including which ones support `IScalar`.

The reference syntax is very simple.

* **By controller name:** The ModuleEmissiveController base class (and therefore all its subclasses) has a `controllerName` property.  (See [Setting up a ModuleEmissiveController](/KSPSnark/IndicatorLights/wiki/Setting-up-a-ModuleEmissiveController) for details.)  You can use that name as a scalar reference, if the module is one of the types supporting `IScalar`.  If a controller on the part has set its `controllerName` to "foo", for example, then you can simply use the string "foo" as a scalar value, which means "go find the controller whose name is 'foo' and use its current output scalar value".
* **By class:** If a controller doesn't set its `controllerName` property (i.e. the value is empty or null), then you can refer to it by its class name, e.g "ModuleResourceLevelIndicator" or "ModuleReactionWheelIndicator" or whatever.

Note that you can only use the class name for a controller if it *doesn't* set a `controllerName`.  Essentially, what using the class name does is, "find the first module on the part of this type that doesn't have a `controllerName` set, and use the output value of that."


---
## Parameterized
This is the most complex (but most flexible and powerful) type of scalar syntax. It allows specifying some complex behaviors by using parameters.

A parameterized scalar has the form:

`functionName(param1,param2,param3,...)`

The number and type of parameters will depend on what the function is.

The following functions are currently supported (more may be added in the future):
* **Linear transforms:** [`scale`](#scale), [`offset`](#offset)
* **Range constraints:** [`range`](#range), [`gt`](#gt), [`lt`](#lt)
* **Aggregation of multiple inputs:** [`maximmum`](#maximum), [`minimum`](#minimum), [`average`](#average)
* **Data type conversion:** [`scalar`](#scalar)

