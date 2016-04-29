## Unity

- Not an option due to licensing
- Well supported by Oculus drift

## Unreal Engine 4

Popular and well-documented but not used that often for data visualization

## Processing

Easy to use but not that fast. 3rd-party integration with Oculus Rift provided by...

https://github.com/kougaku/OculusRiftP5

Getting Processing to work with the Oculus Rift using this library requires Processing 2 (3 is the latest) and also to have the Oculus Runtime installed on the target machine

This library is not really all that well-tested and looks like it was just hacked together. But what’s really nice about it is that 

Sketch code doesn’t require much modification to get working with the Oculus - almost plug-n-play
the developer has a mechanism for getting the orientation of the head (relative to what? to check) from the Oculus SDK, basically it’s in the form of a matrix and we can use that to extract the orientation of the user - this, in turn, gets fed into the 3D audio engine. To see why this is important, imagine a scene which has a sound source to the right. If the user turns 180 degrees without this information being passed to the sound rendering engine, then the panning will be completely wrong.

## VTK

Cross-platform, seems to be possible with Oculus rift.

## Mayavi2

Project which provides a GUI and Python interface to VTK

## Roll-your-own

- http://rifty-business.blogspot.com/2014/03/testing-your-matrix-setup-with-oculus.html
- http://blog.leapmotion.com/vr-essentials-need-build-scratch/
