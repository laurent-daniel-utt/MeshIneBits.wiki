# Tutorial

This is an example showing how to use MeshIneBits. All other informations are in [User Guide](User-Guide).

Using MeshIneBits in order to create a paving list from an 3D model (.stl) is a 5 steps process :

1. **Import**
1. **Slice**
1. **Pave**
1. **Optimize**
1. **Export**

## Preparation

* Java 1.8 (or more recent) installed.
* MeshIneBits (get the latest release).
* A sample stl file: [Blob.stl](Blob.stl). 

## Import

![](images/bars.png) > _![](images/file-o.png) Open_ > Choose the sample file that you've downloaded > _OK_

![Tutorial Import](images/tutorial-import.png)

So far, MeshIneBits only accepts **STL files** as 3D models.

Once valid files will be imported (the status bar indicates _Ready to slice Blob.stl_), the button _![](images/gears.png) Slice model_ will be available for the next step.

## Slice

The slicing process will divide the 3D model into a pile of slices. It will use two parameters, slice height in mm and first slice height which is the level of the first slice from the bottom of the model expressed in term of percentage of slice height. For instance with a slice height of 2 mm and a first slice height of 50%, the firts slice will cut the object at a height of 1mm from its bottom, the next one at 3mm, and so on.

Click on _![](images/gears.png) Slice model_.

It will take time to slice the imported model into a pile of slices. That time will grow with model size. During slincing a progression bar appears at the bottom right.
![Tutorial Slice](images/tutorial-slice.png)

With the slider bar on the right, you can see all the slices, one at a time.

You can also drag and drop or zoom in/out the view freely with your mouse.

Now that the model is sliced, we are ready to apply a pattern to the model, in other words, _pave_. Let's switch to **Template** tab.

## Pave

Look at the _Pattern_ option. In this tutorial, please choose _Improved Brick Pattern_ from the drop down list.

![Tutorial Pave](images/tutorial-pave.png)

The _Pattern parameters_ vary according to chosen pattern. You can explore their details in [Pattern List](Patterns), or get an overall idea by hovering your mouse over their names.

For simplicity, let's keep them as default values.

The _Generate Layers_ button is ready for this task. Click it and wait the process a while.

![Tutorial Pave 2](images/tutorial-pave-2.png)

As soon as the pavement is completed, the view will display our result. The slider bar in your right now will help you navigate through **layers**, instead of **slices**.

Let's move to the last tab, **Review**, which was disabled before the pavement of model.

## Review

![Tutorial Review](images/tutorial-review.png)

Here is our result. We could skip straight to **Export**, but usually, we should filter out all unproduceable bits - or rather **irregular bits**.

### Resolve irregular bits
To be moveable, a bit should be big enough to be taken by the suction cap of the printing machinery. The system check at each nea manoeuver that a suction cap can be apply to bit surface by tring to apply a lift point to the bit. The lift point actually materialize minimum needed surface for the suction cap to work properly. Irregular bits are those that do not present a sufficent surface to find a lift point.

Toggle on _Show irregular bits_. Irregular bits will be colored in red.

**Note**: If _Show lift points_ is checked as well, you will see that these irregular bits do not have their own lift points in their surfaces.

The resolution process is all about moving bits around, replacing them and/or their neighbors with half or quart of bit, or selecting an other slice (which might give us a better pavement).

![Moving Bit](images/moving-bit.png)

### Automated resolution

Some patterns implement their own optimisation algorithm , which will try to resolve bits automatically.

_Improved Brick Pattern_ is one of them, although not 100% working. Try it with _Auto-optimize this layer_ (for the current layer) or _Auto-optimize the generated part_ (for the whole object).

### Manual resolution

**How to move a bit**: Click on a bit. Its surround will change into blue and have 4 arrows allowing it to be moved toward 4 corresponding directions by a predefined distance (usually, a half of width or length).

**How to replace a bit**: Click on a bit. Choose the transformation you want to apply from the buttons under **Review** tab.

## Export

When you are satisfied with the pavement, you can **Export** the result.

Simply: ![](images/bars.png) > _![](images/file-code-o.png) Export XML_ > Choose a name and where to save > _OK_

The exported file is ready for printing.