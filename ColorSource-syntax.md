## What's a ColorSource?

A ColorSource is a common type of property on ModuleEmissiveControllers in IndicatorLights.

It's a string value, written in a syntax that defines where to get the color from.  The syntax for a ColorSource is simple enough to be easy to use, but with enough flexibility to do useful and interesting things.

This page describes the syntax of ColorSource parameters and provides some examples.

### Background: Why is this needed?

A common concept in IndicatorLights is the idea of a "source" for a color:  some "thing" that has an output color that can then be used to perform some task, such as set the color of an emissive.

For example, consider a "blink" controller.  What does it actually do?  Well, it continually switches the emissive back and forth from some color #1 to some other color #2.

So where does it get those colors from?  Well, it would be *possible* to just hard-code the controller for two specific colors-- say, black and white.  It would work just fine... but wouldn't be super interesting.  What if someone wants a blink between some other colors?

Okay, you say, just design the blink controller so that it has a couple of fields on it that it reads from config.  One field would define color #1, and the other field would define color #2.  Now people can set up a blink between any two colors they like, right?

Well, yes... but it's still not as flexible as we might like.  That would be fine if I just want a control that blinks between "red" and "green".  But what if I want one of those colors to be not just literally "red" but rather "whatever the currently configured 'resource full' color is"?  Or "whatever is the current output of *\<some controller\>*"?

What we really need is a simple "color definition language" that allows flexibly specifying where to get a color from, so that we can define this flexible concept in the config file for a part.  That's what a ColorSource is.

---
## Types of ColorSource

The following types of ColorSource are supported:

* Literal colors (e.g. "red")
* Default (logical) colors (e.g. "off", or "resource full", or "scientist")
* Reference (e.g. "whatever the current output is of controller X")
* Functional (e.g. "a repeating blink between *\<some color source\>* and *\<some other color source\>*")

The following sections describe the syntax for each of these types of ColorSource.

---
## Literal color

This is the simplest form of ColorSource; it just specifies the RGB components of a constant color.

A literal ColorSource has the form:

**`#dddddd`**

...where the `d`'s are hexadecimal digits 0-9, A-F.  The first two digits are the red component, the next two are green, the last two are blue.  Some examples:

* `#000000` - black
* `#FF0000` - red
* `#00FF00` - green
* `#0000FF` - blue
* `#FFFFFF` - white

...You actually won't find many instances of literal colors in the part config that comes with IndicatorLights. That's because choosing a color like this means that the user can't *configure* it, which isn't super user-friendly.

However, one place you *will* see a lot of this syntax is in the `config.xml` config file that the mod writes to `PluginData/IndicatorLights` when it runs; that's where the default colors are configured (see next section).


## Default (logical) color

IndicatorLights makes extensive use of "default" (logical) colors. These are colors that are specified by *role* rather than as a particular RGB value.

A default ColorSource has the form

**`$Name`**

...where "Name" must be one of a set of pre-defined values.  You can find the full list of these values in the enum located in [DefaultColor.cs](/KSPSnark/IndicatorLights/blob/master/src/DefaultColor.cs). Some examples of default ColorSources:

* `$Off`
* `$LowResource`
* `$DockingCrossfeedOn`

...there are quite a few of these, and the list is gradually growing as IndicatorLights adds new features.

With the exception of `$Off` (which is hard-coded to black), the RGB value for every one of these logical colors is read at run time from the `PluginData/IndicatorLights/config.xml` file.  This is important, because it allows users to configure these colors to suit themselves.  That's not just a matter of personal taste-- a significant portion of the population has color-blindness issues, and may have trouble distinguishing certain colors.


## Reference
TODO

## Functional
TODO