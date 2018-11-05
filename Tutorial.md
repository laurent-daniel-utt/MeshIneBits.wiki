# Tutorial

This is an example showing how to use MeshIneBits. All other informations are in [User Guide](User-Guide).

There are basically 5 steps in MeshIneBits:

1. **Create**
    1. (Optional) Reorientate
1. **Slice**
1. **Pave**
1. **Optimize**
1. **Export**

## Preparation

* Java 1.8 (or more recent) installed.
* MeshIneBits (get the latest release).
* A sample stl file: [Blob.stl](Blob.stl). 

## Create

You will create a new Mesh by importing a STL model.

Simply click <img src="images/mesh-new.png" width=20> or _CTRL + N_.

Choose the **Blob.stl** forementionned.

Once the file is imported (the status bar indicates _Ready to slice Blob.stl_), the Mesh is created and you're ready for the next step.

## Slice

Click on <img src="images/mesh-slice.png" width=20> or _Alt + S_.

It will take time to slice the imported model into a pile of empty layer. The greater the model, the longer the spent time.

It will take time to slice the imported model into a pile of slices. That time will grow with model size. During slicing a progression bar appears at the bottom right.
![Tutorial Slice](images/tutorial-slice.png)

With the slider bar on the right, you can see all the slices, one at a time.

You can also drag and drop or zoom in/out the view freely with your mouse and scroll mouse.

### Reorientate (Optional)

In case you wish to reorientate your model, MeshIneBits provides a simple 3D view to apply your modifications.

Open the 3D view by clicking <img src="images/view-3D.png" width=20> or _Alt + 3_.

![Tutorial 3D View](images/tutorial-3Dview.png)

## Pave

Please click <img src="images/mesh-pave.png" width=20> or _Alt + P_.

In this tutorial, please choose _Improved Brick Pattern_ from the drop down list.

![Tutorial Pave](images/tutorial-pave.png)

The _Pattern parameters_ will change in accord of the chosen pattern. You can get an overall idea by hovering your mouse over their names.

For simplicity, let's keep them as default values.

Click **Start** to begin the paving process.

![Tutorial Pave 2](images/tutorial-pave-2.png)

As soon as the pavement is completed, the view will display our result. The slider bar in your right now will help you navigate through **Layer**s.

### Dynamic pavement (Optional)

If you want to replace the pattern on current layer, you can do so by clicking <img src="images/layer-pave.png" width=20> or _Alt + Shift + P_. Then you click **Start** to pave.

MeshIneBits also give you opportunities to:
* **Pave Region**: Click <img src="images/layer-region.png" width=20> to open utility panel. Then click <img src="images/region-select.png" width=20> to begin choosing zone. _ENTER_ to close the region. Thus you can apply an other pattern.
* **Pave Fill**: Click <img src="images/layer-fill.png" width=20> to open utility panel. Choose your prefered pattern then **Start** to pave.

## Optimize

Here is our pavement. We could skip straight to **Export**, but usually, we should filter out all _unproduceable bits_ - or rather **irregular bits**.

Toggle on _Show irregular bits_ <img src="images/bit-irregular-toggle.png" width=20> or _Shift + 2_. Irregular bits will be colored in red.

**Note**: If _Show lift points_ <img src="images/bit-liftpoint-toggle.png" width=20> (_Shift + 3_) is checked as well, you will see that these irregular bits do not have their own lift points in their surfaces.

The resolution process is all about moving bits around, replacing them and/or their neighbors with half or quart of bit, or selecting an other slice (which might give us a better pavement).

### Automated resolution

Some patterns implement their own optimisation algorithm , which will try to resolve bits automatically.

_Improved Brick Pattern_ is one of them, although not 100% working. Try it with _Optimize Layer_ <img src="images/layer-optimize.png" width=20> (_Alt + Shift + O_ for the current layer) or _Optimize Mesh_ <img src="images/mesh-optimize.png" width=20> (_Alt + O_ for the whole Mesh).

### Manual resolution

**How to move a bit**: Click on a bit. Its surround will change into blue and have 4 arrows allowing it to be moved toward 4 corresponding directions by a predefined distance (usually, a half of width or length).

![Moving Bit](images/moving-bit.png)

You can select and move multiple bits at once.

**How to replace a bit**: Click on bits. Choose the transformation you want to apply from the vertical toolbar. <img src="images/bit-half-length.png" width=20> <img src="images/bit-half-width.png" width=20> <img src="images/bit-quart.png" width=20> <img src="images/bit-delete.png" width=20> <img src="images/bit-restore.png" width=20>

**How to add new bit**: Click on <img src="images/bit-new.png" width=20> or _Alt + N_. You will enter the bit creation mode. You can toggle this mode by click on <img src="images/selection-tool.png" width=20>.

![Adding Bit](images/add-bit.png)

A bit preview will follow your mouse, indicating the shape of new bit if you want add at your current position. Blue means "good bit", which will result a regular bit. In contrast, red means irregular bit that we should avoid.

By holding CTRL and scrolling mouse, you can rotate your bit preview and choose a new direction.

_Auto crop_ will tell the program to automatically cut out the bit when it collides with others.

_Space around bit_ surrounds your bits an empty border.

You can choose different shapes of new bits by toggling buttons <img src="images/bit-half-length.png" width=20> <img src="images/bit-half-width.png" width=20> <img src="images/bit-quart.png" width=20> <img src="images/bit-restore.png" width=20>.

**Note**: you can only add bits after *****paving*****.

## Export

When you are satisfied with the pavement, you can **Export** the result.

Simply : <img src="images/xml-export.png" width=20> > Choose a name and where to save > _OK_

The exported file is ready for printing.