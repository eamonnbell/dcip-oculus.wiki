Survey of 3D data vis engines
Unity

Not an option due to licensing
Well supported by Oculus drift

Unreal Engine 4

Popular and well-documented but not used that often for data visualization

Processing

Easy to use but not that fast. 3rd-party integration with Oculus Rift

VTK

Cross-platform, seems to be possible with Oculus rift.

Mayavi2

Project which provides a GUI and Python interface to VTK


Processing 2 

Peasycam 

When you make a 3D sketch in Processing, the viewport is fixed by default. So you don’t have any control over what you see and where you are looking. And handling all that junk is a pain in the butt. So I use something called Peasycam which is a library for Processing that provides a simple “Camera” object that is controlled by the mouse. You can basically code up your scene as normal and then instantiate a PeasyCam and set it up pointing (usually by default) at the origin with a min and max zoom distance which is user setupable. 

Its models takes a bit of getting used to - you have imagine the camera mounted on the surface of sphere distance R away from the co-ordinates which it’s pointing to. And you control the position of the camera on this sphere, and the size of R (“zoom”). So, it’s constrained in some way. I guess you could use keyboard input to move around its focal point which is tantamount to moving the camera rig, but the main thing to remember is that it’s constrained in some way which might lead to frustration. Note that Peasycam only seems to work with Processing 2.

OCD 

OCD is another camera rigging library which allows for a lot more complicated interactions than peasycam. As a result it’s a lot more difficult to get going out of the box. Since the present final output is going to target the Oculus, I didn’t agonize too much over this. Using the mouse to control the viewport/camera was only going to be for development purposes anyway

Oculus Rift code available

Documentation is mostly for P2 rather than P3; probably better to stick with the older one

http://mrfeinberg.com/peasycam/

OCD we should probably leave for another time: allows greater control over user input and mouse/keyboard behavior. Peasycam is good for getting a quick sketch sort of ready to go.

Interesting weirdness when you try to place text in 3D space; probably should use a library of some sort. e.g. vertext? http://www.ghost-hack.com/p5/vertext/

Lynda.com tutorials only OK; gets you so far.

Probably want to end up importing data as a TSV file rather than anything else that might be fancier

Nice Processing.org tips here:

https://amnonp5.wordpress.com/2012/01/28/25-life-saving-tips-for-processing/

https://github.com/kougaku/OculusRiftP5

Getting Processing to work with the Oculus Rift using this library requires Processing 2 (3 is the latest) and also to have the Oculus Runtime installed on the target machine

This library is not really all that well-tested and looks like it was just hacked together. But what’s really nice about it is that 

sketch code doesn’t require much modification to get working with the Oculus - almost plug-n-play
the developer has a mechanism for getting the orientation of the head (relative to what? to check) from the Oculus SDK, basically it’s in the form of a matrix and we can use that to extract the orientation of the user - this, in turn, gets fed into the 3D audio engine. To see why this is important, imagine a scene which has a sound source to the right. If the user turns 180 degrees without this information being passed to the sound rendering engine, then the panning will be completely wrong.

Excellent talk about the perceptual limitations to developing for VR 
http://www.gdcvault.com/play/1020714

Really good for getting a sense as to what the perceptual limitations are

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



Other ideas for a blog post:
perceptual limitations and motivations in VR programming
visual
psychoacoustics (especially sound source localization issues)

Getting Rift to work on Linux
https://codelab.wordpress.com/2015/04/02/proper-oculus-rift-dk2-setup-on-gnulinux/

What am I using now
http://askubuntu.com/questions/23238/how-can-i-find-what-video-driver-is-in-use-on-my-system


