Afterglow is designed to work with MIDI controllers and DJ equipment. You can bind physical controller elements to show variables, and sync the BPM of the show master metronome to MIDI clock pulses from a DJ controller or mixer. (Although if you have professional Pioneer gear, you are better off syncing the metronome to the Pro DJ Link via an Ethernet cable.)

> These examples assume you are in a Clojure REPL with Afterglow loaded,
> in the namespace `afterglow.examples`. This is the default namespace you
> get if you check out the project and run `lein repl`.

## Mapping a Control to a Variable

Here is an example of how I can have a knob on one of my MIDI controllers set the hue of all the lights. It shows up with a MIDI port name of `SLIDER/KNOB`, and its first rotary controller is control 16 on channel 0. I can map that to set a show variable `knob-1` to the values 0-360 (the legal hue values):

    (show/add-midi-control-to-var-mapping sample-show "Slider" 0 16 :knob-1 :max 360)

Then I can create a global color cue based on that variable:

    (show/add-function! sample-show :color
      (global-color-cue
      (params/build-color-param sample-show :s 100 :l 50 :h :knob-1)))

TODO: Implement MIDI spy tool to help with this.