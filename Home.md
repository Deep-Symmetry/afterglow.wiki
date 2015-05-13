## What is Afterglow?

Afterglow is a functional lighting controller, written in Clojure, intended to enable DJs and producers to create spectacular lighting effects with DMX-controlled stage and effect lighting, which are related in deep ways to the phrasing of the music being played. Currently, the lighting effects and fixture definitions are written and organized through Clojure code, so you will either need to learn Clojure or work with a Clojure programmer to create new ones, but they are controlled through MIDI control surfaces or Open Sound Control, so once they are set up, there is great flexibility in how you can perform them.

Someday a user interface for building shows and fixture definitions may be created, either within Afterglow, or as a companion project, but that is not currently planned.

This wiki is intended to help orient you in how to work with and extend Afterglow. It is just a sketch for now, but will hopefully grow quickly.

* TODO: Explain basic effect architecture, and the DMX rendering loop.
* [[Examples of Creating Effects|effect-examples]]
* [[MIDI Mapping and Beat Sync|midi-mapping-and-beat-sync]]
