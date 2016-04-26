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

![](http://i.imgur.com/F1TpYci.png)

Since the data binding feature works by adding a bunch of PrimitiveGroups to a scene, we could just generate those manually and skip out the whole right system on the diagram above.

## Interactions

### 3D drawing and animation 

There is exactly one Scene in the application, which contains a list of PrimitiveGroups, which themselves contain Primitives. A Primitive corresponds to a single data point: one row of the CSV input. A Primitive has a location in 3D space, as well as a velocity, which allows for the animated restructuring of the Primitives on the fly. Some simple primitives are included: a sphere (PrimitiveSphere), a cube (PrimitiveCube). New Primitives must subclass the Primitive class (which should never be instantiated: it is an abstract class). Primitives must have display() and update() methods. The display() method contains the calls to Processing’s draw functions (e.g. box()). At this point, you realize that Primitive should (and can) be implemented as a Java interface. After all, Processing.org is Java at base. The Scene also contains an Axis object which can be switched on or off.

### Data Visualization

How do we generate the Primitives per the contents of the data file? And according to what rules? In many ways, this is the heart of any visualization engine. The concept of a DataBinding is introduced.

A DataBinding realizes a one-way mapping from the columns of a data source (i.e. kinds of data) to the properties of a Primitive, by returning a PrimitiveGroup which contains one Primitive for every row in the data source (read by the DataHandler, which is a very thin wrap around Processing’s Table object).

The mapping is specified by the contents of a DataBindingSchema, which is a hashmap (read in from a YAML file, see examples 1 2) in which the keys are the properties of Primitives and the values are column names in the data source. As a consequence, the DataBindingSchema specifies how the visual properties of Primitives respond to the data stored in the CSV file that is being read in. The DataBinding also has a validation method which throws a custom exception when the DataBindingSchema refers to column names and/or primitive properties which do not exist. It will ultimately also do type-checking.

## Display flexibility 

Because the main class that represents a discrete entity in the virtual space thinly wraps basic Processing draw functions, the code can be used flexibly with a number of different other Processing tools.

It can be used:

1. To display the 3D scene to a regular display
2. To display the 3D scene on an Android smartphone with limited head-tracking for use with Google Cardboard
3. To display the 3D scene on an Oculus Rift DK2 with full head-tracking

Each of these display methods have a number of software/hardware prerequisites and limitations. When writing code for the different display methods, the greatest difference will be in the location of the `scene.display()` invocation in your code, which depends on the method you have chosen.

I (will) have created minimal examples for each of methods in the minimal_examples/ subfolder of the current repository.

### Using a regular display

Prerequisites:
- Processing 2 or higher

Optional:
- A library that will handle mouse events and map them to 3D camera actions (e.g. PeasyCam).

### Using Google Cardboard with Android

Prerequisites:

- Processing 3 or higher
- Processing for Android add-on
- Android SDK (Processing for Android should download this automatically for you if it is not installed on your computer already)
- Android Smartphone (> 4.0.0)
- The correct version of the SDK for your target platform: i.e. the version of Android you are currently running on the device you plan to use with Cardboard
- Google Cardboard viewer of any kind

### Using Oculus Rift DK2

Prerequisites:

- Processing 2.1.1 only
- Oculus Rift SDK 0.5 for your platform
- Working Oculus Rift DK2

Note that this set-up with the current codebase has only been tested on Mac OS X.

