Audio

Really basic audio support was introduced in Processing 3. You can play wav files and do really basic synthesis. But this isn’t enough for 3D sound

There’s a library for Processing that gets it to talk to SuperCollider which is a realtime sound synthesis engine which has a couple of libraries that 3D audio spatialization

There’s also something called Beads which is well-documented. It’s an audio processing and synthesis framework and all the examples in the manual are for Processing. So it’s useful but it doesn’t do any 3D spatialization; that would have to be done from scratch using the audio primitives in Beads. Maybe for a longer-term project which tries to do something new with 3D audio.

There are quite a few proprietary engines for 3D sound
Unity has a plugin that talks to SuperCollider
FMOD is a commercial-grade sound manipulation program that’s free for educational use
Thrive just joined Google (http://www.mee.tcd.ie/thrive/)
http://realspace3daudio.com/ - untested
https://twobigears.com/ - untested


OpenAL is a cross-platform audio application programming interface (API). It is designed for efficient rendering of multichannel three-dimensional positional audio. Its API style and conventions deliberately resemble those of OpenGL.
Wikipedia

That’s exactly what we want. However, all it does (apparently) to simulate motion in 3D space is 

OK, so how do we want to make this work. My first thought was to do something like this:



So, Processing would do all the visual rendering and keep track of the location of sound sources and the associated audio sample files, and communicate this to a custom-made Python 3D Audio Server which would use something like OpenAI to actually generate the 3D spatialization. I thought we could use something like the OpenSoundControl (OSC) protocol to transmit the information between the visual rendering system (Processing + rift) to the audio part of the system (Python + system audio/headphones)

But because Processing basically is Java (probably TMI to go into details--not that I’m even fully sure of what those details are here…) you can load up any old Java code into your Processing sketch. So I started looking around for 3D audio libraries for Java.

https://gitlab.com/eddiejones/jreality

I settled on a Java port (wrapper?) for a C++ library that does 3d graphics and 3d audio called SFML - the Java wrapper is called JSFML.

http://jsfml.org/

Unfortunately, the most recent release of the library was in 2013 - but it worked!

It uses OpenAL after all in the background

There’s only JavaDoc docstrings for documentation so I had to look at the C++ documentation for clarification as to how to use the objects in the port, but it was pretty one-to-one in terms of objects just the syntax took a bit of getting used to. So, perhaps I’ll do a tutorial about how to use JSFML in a project - maybe one where the listener is being orbited by a sound source (like a bee)

Docs for C++
http://www.sfml-dev.org/tutorials/2.0/audio-sounds.php

JavaDoc for JSFML (the Java wrapper)
http://jsfml.org/javadoc/

Have to use a Java library

Maybe should use SuperCollider?

- [Create binaural soundscapes using SuperCollider and HRTFs](https://audioprogramming101.wordpress.com/2014/03/04/create-binaural-soundscapes-using-supercollider-and-hrtfs/)
- [SuperCollider client for Processing](http://www.erase.net/projects/processing-sc/)