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

Other ideas for a blog post:
perceptual limitations and motivations in VR programming
visual
psychoacoustics (especially sound source localization issues)

Getting Rift to work on Linux
https://codelab.wordpress.com/2015/04/02/proper-oculus-rift-dk2-setup-on-gnulinux/

What am I using now
http://askubuntu.com/questions/23238/how-can-i-find-what-video-driver-is-in-use-on-my-system