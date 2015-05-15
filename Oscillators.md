Oscillators in Afterglow are a flexible way of turning the timing information tracked by metronomes into waveforms that can be used to make lights do interesting things. They can be related to the beats or bars of the metronome, or multiples or fractions thereof, and can be sawtooth, triangle, square, or sine waves. 

```clojure
(afterglow.effects.oscillators/sawtooth-beat)
```

Returns an oscillator which generates a [sawtooth wave](http://en.wikipedia.org/wiki/Sawtooth_wave) relative to the phase of the current beat. At the start of the beat, the value will be 0.0, and at the end of the beat, the value will have grown linearly to 1.0. If you pass a `true` argument to the function, the wave will be reversed, so it starts at 1.0 and falls to 0.0.

TODO: Finish, after changing oscillators to take keyword parameters, and support phrases.