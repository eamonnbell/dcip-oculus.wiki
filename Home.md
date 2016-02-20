Interesting weirdness when you try to place text in 3D space; probably should use a library of some sort. e.g. vertext? http://www.ghost-hack.com/p5/vertext/

Lynda.com tutorials only OK; gets you so far.

Probably want to end up importing data as a TSV file rather than anything else that might be fancier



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