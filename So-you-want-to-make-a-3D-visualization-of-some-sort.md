I have written a number of Processing classes that should make the task a little bit easier. In particular, position and movement animations are taken care of. 

The system was originally conceived as a data visualization and sonification demo, so it includes code that populates a 3D scene according to the contents of a data file (CSV). However, that code is independent of the 3D scene management features, and can be omitted without consequence.

The classes are:

- 3D drawing and animation
    - `Axis`
    - `HUD`
    - `PrimitiveGroup`
    - `Primitive`
    - `Scene`

- Data visualization
    - `DataBinding`
    - `DataBindingSchema`
    - `DataHandler`

- Data sonification
    - `VRListener`

- Utility
    - `Palette`


Because the main class that represents a discrete entity in the virtual space thinly wraps basic Processing draw functions, the code can be used flexibly with a number of different other Processing tools.

It can be used:

1. To display the 3D scene to a regular display
2. To display the 3D scene on an Android smartphone with limited head-tracking for use with Google Cardboard
3. To display the 3D scene on an Oculus Rift DK2 with full head-tracking

Each of these display methods have a number of software/hardware prerequisites and limitations. When writing code for the different display methods, the greatest difference will be in the location of the `scene.display()` invocation in your code, which depends on the method you have chosen.
