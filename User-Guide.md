# User Guide
Version 0.2

![MeshIneBits banner](images/MeshIneBits.png)

## Starting MeshIneBits

_**Requirements:**_ Java 1.8+

In order to launch MeshIneBits, please double-click the file **MeshIneBits.jar**, or _Right click > Open_. The front window will resemble this (its menu may vary between different versions):

![MeshIneBits interface](images/Interface.png)

## Terminology
Term | Meaning in MeshIneBits
--- | ---
Bit | A unit to build the model. Currently, it is a parallelepiped.
Bit2D | A flat geometry to fill the slice. 
Bit3D | A set of Bit2D to fill the layer.
Cut paths | A path to follow in order to cut  away the bit's unneccessary part.
Irregular bit | A bit which does not have enough surface area for the lift point, therefore will not be produceable since not moveable.
Layer | A group of slices. A layer may have more than one slice, but has only **one** slice as its 2D representation and also as it is used as a base to build up its 3D geometry.
Lift point | A circle where the suction cup will pick up the bit.
Model | A STL(StereoLithography) file imported.
Optimize | Same as resolve. 
Pave | Fill the bit into the slice, following the pattern.
Pattern | The law that will be followed to spacially assemble the bits in ordre to fill a layerand consequently the algorithm to do so.
Resolve | Eliminate the irregular bit by using a strategy consisiting in replacing it or an other with either a half or a quarter of bit, and/or reorganizing the surrounding ones.
Slice | The 2D projection of model onto a horizontal plane at an altitude.
Suction cup diameter | Diameter of lift point.
Template | the template is actually a file where we would record a Patern. It is in our intention a crude way to make MeshIneBits modular with a "kind of" rustic plug-in system.

## Interface

![MeshIneBits interface explained](images/InterfaceExplained.png)

### Menu
It has a main menu button and different tabs.

![Menu](images/menu.png)

#### Main Menu

* _![](images/file-o.png) Open Model_: Open a stl file.
* _![](images/times.png) Close Part_: Close the current file.
* _![](images/conf-o.png) Load pattern configuration_: Load customized preferences for a specific pattern.
* _![](images/conf-save.png) Save pattern configuration_: Store customized preferences of a specific pattern.
* _![](images/file-code-o.png) Export XML_: Export the result as XML file.
* _![](images/info-circle.png) About_: Informations about MeshIneBits and help.

#### Slicer

![Slicer Tab](images/slicer.png)

Options of slicer. This is the first operation to do, before **paving** the model by standard bits.

![Slicer options](images/slicer-options.png)

_**Attention**_: _Slice height_ is different from _bit height_. (And _Slice height_ must be smaller than _bit height_ in order to have 1 slice per bit)

In MeshIneBits, each slice stands for a posibility of paving bits into a layer. In case that we cannot resolve all irregular bits, we can change _Selected slice_ in **Review** tab.

#### Template

![Template Tab](images/template.png)

Options of paving. As soon as the model is sliced, we can pave bits into it. You can modify as you wish (or you can let them as default). Then, click _Generate layers_ to start the main task of MeshIneBits.

* _Bits options_: Adjust the size of bit.
* _Pattern_: choose a pattern.
    * ~~External pattern can be loaded via _More_~~(not yet implemented)
    * Hovering mouse over chosen pattern's name to get an idea about what it is and how to use it.
    * Consult the [Patterns page](Patterns) to get the details.
* _Template options_: Configuring parameters of that pattern.
    * Each pattern will have its own set of parameters.
    * You can save or load your prefered configuration via: ![Main Menu](images/bars.png) > _Load/Save pattern configuration_.
    * **Note**: Loaded parameters not recognized by the current pattern will be discarded.
    * Parameter's value can accept real number or a set of real numbers. (Depending on pattern)
* _Compute_: Balancing some last parameters of whole object.

**Note**: you can get explanation of each parameter by hovering your mouse over its name.

#### Review

![Review Tab](images/review.png)

Revision of bits filling the model. You can modify the distribution and fix the _irregular bits_ manually or automatically.

This tab is accessible if and only if the model is paved (by _Generate layers_ of **Template** tab).

* _Display options_: Toggle supplementary informations about the current pavement.
* _Selected slice_: Each layer contains a certain number of slices. The selected slice is calculated by default from _Default slice to select_ of _Compute_ in **Template** tab.
* _Replace bit_: Choose a bit in **View** then apply one of these options:
    * ![](images/cut-length.png): Cut half of width, keep the length.
    * ![](images/cut-width.png): Cut half of length, keep the width.
    * ![](images/cut-quart.png): Cut half of length and half of width.
    * ![](images/delete-bit.png): Remove the bit.
    * ![](images/full-bit.png): Restore the full bit. (Not effective if applying after removing)
* _Auto-optimizing bits' distribution_: Automtically try to resolve the irregular bits (colored by red if _Show irregular bits_ is toggled on). Result depends on algorithm implemented in pattern.

### View

![View part](images/view.png)

The view show us the result of slicing and pavement of each layer in 2D. 3D view is currently in development. You can experience it with the lastest build.

The zoomer allows 5x larger maxium. You can zoom in/out with the bottom slide bar or by rolling the middle mouse button.

Click and drag the figure to move around.

Navigate to a layer/slice with the left slide or by _right click + rolling middle mouse button_.

_**Control bits after paving**_: Clicking on a bit will call up 4 arrows on its edges, which allows to freely move this bit around.

**Note**: If the bit is moved out of border of layer (slice), it will be removed _permanently_.

### Status bar

Display what MeshIneBits is doing and its progress.