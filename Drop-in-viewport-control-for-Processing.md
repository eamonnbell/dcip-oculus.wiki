## Peasycam 

When you make a 3D sketch in Processing, the viewport is fixed by default. So you don’t have any control over what you see and where you are looking. And handling all that junk is a pain in the butt. So I use something called Peasycam which is a library for Processing that provides a simple “Camera” object that is controlled by the mouse. You can basically code up your scene as normal and then instantiate a PeasyCam and set it up pointing (usually by default) at the origin with a min and max zoom distance which is user setupable. 

Its models takes a bit of getting used to - you have imagine the camera mounted on the surface of sphere distance R away from the co-ordinates which it’s pointing to. And you control the position of the camera on this sphere, and the size of R (“zoom”). So, it’s constrained in some way. I guess you could use keyboard input to move around its focal point which is tantamount to moving the camera rig, but the main thing to remember is that it’s constrained in some way which might lead to frustration. Note that Peasycam only seems to work with Processing 2.

## OCD 

OCD is another camera rigging library which allows for a lot more complicated interactions than peasycam. As a result it’s a lot more difficult to get going out of the box. Since the present final output is going to target the Oculus, I didn’t agonize too much over this. Using the mouse to control the viewport/camera was only going to be for development purposes anyway
