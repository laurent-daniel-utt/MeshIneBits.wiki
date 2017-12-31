# Tutorial

This is an example showing how to use MeshIneBits. All other informations are in [User Guide](../User-Guide).

There are basically 5 steps which you can realise with a 3D model (.stl) in MeshIneBits:

1. **Import**
1. **Slice**
1. **Pave**
1. **Optimize**
1. **Export**

## Preparation

* Java 1.8 (or more recent) installed.
* MeshIneBits (get the latest release).
* A sample stl file: [Blob.stl](../Blob.stl). 

## Import

![](../images/bars.png) > _![](../images/file-o.png) Open_ > Choose the sample file that you've downloaded > _OK_

![Tutorial Import](../images/tutorial-import.png)

For a moment, MeshIneBits only accepts **STL files** as 3D models.

Once a valid file is imported (the status bar indicates _Ready to slice Blob.stl_), the button _![](../images/gears.png) Slice model_ will be available for the next step.

## Slice

Click on _![](../images/gears.png) Slice model_.

It will take time to slice the imported model into a pile of slices. The greater the model, the longer the spent time.

![Tutorial Slice](../images/tutorial-slice.png)

With the slider bar on the right, you can see all the slices, one at a time.

You can also drag and drop or zoom in/out the view freely with your mouse.

Now that the model is sliced, we are ready to apply a pattern to the model, in other words, _pave_. Let's switch to **Template** tab.

## Pave

Look at the _Pattern_ option. In this tutorial, please choose _Improved Brick Pattern_ from the drop down list.

![Tutorial Pave](../images/tutorial-pave.png)

The _Pattern parameters_ will change in accord of the chosen pattern. You can explore their details in [Pattern List](../Patterns), or get an overall idea by hovering your mouse over their names.

For simplicity, let's keep them as default values.

The _Generate Layers_ button is ready for this task. Click it and wait the process a while.

![Tutorial Pave 2](../images/tutorial-pave-2.png)

As soon as the pavement is completed, the view will display our result. The slider bar in your right now will help you navigate through **layers**, instead of **slices**.

Let's move to the last tab, **Review**, which was disabled before the pavement of model.

## Review

![Tutorial Review](../images/tutorial-review.png)

Here is our result. We could skip straight to **Export**, but usually, we should filter out all unproduceable bits - or rather **irregular bits**.

### Resolve irregular bits

Toggle on _Show irregular bits_. Irregular bits will be colored in red.

**Note**: If _Show lift points_ is checked as well, you will see that these irregular bits do not have their own lift points in their surfaces.

The resolution process is all about moving bits around, replacing them and/or their neighbors with half or quart of bit, or selecting an other slice (which might give us a better pavement).

![Moving Bit](../images/moving-bit.png)

### Automated resolution

Some patterns implement its own algorithm of optimizing, which will try to resolve bits automatically.

_Improved Brick Pattern_ is one of them, although not 100% working. Try it with _Auto-optimize this layer_ (for the current layer) or _Auto-optimize the generated part_ (for the whole object).

### Manual resolution

**How to move a bit**: Click on a bit. Its surround will change into blue and have 4 arrows permitting push it in 4 corresponding directions by a predefined distance (usually, a half of width or length).

**How to replace a bit**: Click on a bit. Choose the transformation you want to apply from the buttons under **Review** tab.

## Export

When you are satisfied with the pavement, you can **Export** the result.

Simply: ![](../images/bars.png) > _![](../images/file-code-o.png) Export XML_ > Choose a name and where to save > _OK_

The exported file is ready for printing.