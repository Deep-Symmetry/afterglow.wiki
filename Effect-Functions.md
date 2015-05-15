Effect functions determine what a light or group of lights are doing at a given moment in time. When creating an effect function, you assign one or more [[Fixtures|fixtures]] to it, and it will generate control values for only those fixtures. The fixture channels affected by the effect depend on the kind of effect it is, and are grouped into several primary categories. The simplest kinds of effects apply to a single channel per fixture, or perhaps per head, if the fixture has multiple independent light-emitting heads. A very common single-channel effect is the [dimmer effect](#dimmer-effects).

Many effects assign [colors](#color-effects) to lights, which often involves multiple channels. RGB fixtures will use three channels, one each for the red, green, and blue levels which make up the color. Some fixtures add other LED colors, such as amber, white, and even ultraviolet. Other fixtures simply use a rotating color wheel to pick from a fixed set of colors, using a single channel. Regardless of how the color is finally produced, at most stages of effect processing, Afterglow works in terms of the [[color itself|working-with-color]], allowing you to blend, lighten, darken, shift hue, and the like so you can produce interesting looks, without regard to details of fixture implementation. It is only at the [[final rendering stage|the-rendering-loop]] that the color is broken down into channel assignments.

Another important category of effects control the [position](#motion-effects) of moving-head fixtures. These work in terms of a desired 3D attitude, with transformation operations, and at the last stage of rendering, convert that to pan and tilt channel values, with reference to the angle at which the fixture has actually been hung.

##Dimmer Effects

To set the dimmer level of a fixture, use:

```clojure
(afterglow.effects.dimmer/dimmer-cue level show fixtures htp?)
```

This effect finds all the dimmer channels associated with the specified fixtures (there may be multiple, if the fixture has more than one light-emitting head), and assigns them a level. 0 is off, 255 is maximum brightness. If `htp?` is true, uses highest-takes-precedence rules when replacing any earlier or lower-priority effects which attempted to set this particular dimmer in the current rendering cycle. In other words, if an earlier effect chose a higher value, let it win, otherwise use the value this effect wants. If `htp?` is false, this effect will simply overwrite any previous assignments it finds for the dimmers it is controlling. Omitting `htp?` is the same as passing a `true` value.

The `show` parameter is necessary, as in almost all Afterglow functions, to create the cue in the proper show, and access the other attributes of the show.

> If you want your dimmer cue to affect only one head of a fixture, you can pass it just that head,
> rather than the entire fixture.

For some fixtures, generally those with a single, white light source, the dimmer is the only thing that determines the amount of light output. For color-mixing fixtures like RGB LED lights, each color channel has its own separate brightness level, and then dimmer scales the actual output of the light, so the final brightness will be a combination of both. In other words, if the red channel is set to 50% brightness, and the dimmer is also set to 50% brightness, the final red output will be at 25% brightness.

In addition to passing in a literal number for the `level` parameter, you can pass a [[Dynamic Parameter|dynamic parameters]] whose value depends on a [[Metronome|metronomes]], the physical location or orientation of the head, or a show variable, perhaps [[bound|midi-mapping-and-beat-sync#mapping-a-control-to-a-variable]] to a MIDI control surface. It often makes sense to use [[oscillated parameters|dynamic-parameters#oscillated-parameters]] with dimmer cues.

> If you have color effects running for a light and you aren’t seeing anything, make sure
> you have a dimmer effect setting the dimmer to some visible level.

##Color Effects

One of the most common basic effects you will be using to create the looks you want is the color cue. To assign a color to a fixture (which will assign colors to all of the fixture’s heads), or a single head of a fixture, pass the fixture or head to:

```clojure
(afterglow.effects.color/color-cue name color show fixtures)
```

The `name` parameter is intended to help identify the purpose of the effect, and shows up when examining the created effect. Put something descriptive in there, or use a function like `afterglow.examples/global-color-cue` which builds the cue for you, figuring out a reasonable name in many cases. This parameter may actually go away completely soon, as it is not clear how useful the name is.

The `color` parameter is where you specify the color to assign to the lights. It can be a string, specifying the name of a color understood by the [jolby/colors](https://github.com/jolby/colors) library, or an object returned by one of the factories in that library as described in [[Working with Color|working-with-color]].

In addition to passing in a literal number for the `color` parameter, you can pass a [[Dynamic Parameter|dynamic-parameters]] whose value depends on a [[Metronome|metronomes]], the physical location or orientation of the head, or a show variable, perhaps [[bound|midi-mapping-and-beat-sync#mapping-a-control-to-a-variable]] to a MIDI control surface. The flexibility offered by [[dynamic color parameters|dynamic-parameters#color-parameters]] is huge, especially when combined with [[oscillated parameters|dynamic-parameters#oscillated-parameters]]. Learning how to effectively leverage these in combination with each other will enable you to create most of the basic lighting looks you need.

The `show` parameter is necessary, as in almost all Afterglow functions, to create the cue in the proper show, and access the other attributes of the show.

> Remember that if aren’t seeing anything when you have assigned color effects to a fixture
> to make sure you also have a dimmer effect setting that fixture’s dimmer to some visible level.

##Motion Effects

These are not yet implemented.

##Complex Effects

### Metronome

The Metronome cue is a great way to check the synchronization of the show metronome with your DJ software or mixer, and is a nice example of how to write a cue that is driven by a metronome.

```clojure
(afterglow.effects.color/metronome-cue fixtures
  :down-beat-color color1 :other-beat-color color2)
```

Creates an effect function which flashes the heads of the supplied fixtures one color on the down beat and another color on the other beats of the show metronome. The two color keyword parameters are optional; if they are omitted, the down beat color is a lightened red, and the other beat color is a darkened yellow.

### Sparkle

To be implemented very shortly!