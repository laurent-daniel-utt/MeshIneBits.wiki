# User Guide
Version 0.4

![MeshIneBits banner](images/MeshIneBits.png)

## Starting MeshIneBits

_**Requirements:**_ Java 1.8+

In order to launch MeshIneBits, please double-click the file **MeshIneBits-vX.Y.Z.jar**, or _Right click > Open_. The front window will resemble this (its menu may vary between different versions):

![MeshIneBits interface](images/Interface.png)

## Terminology
Term | Meaning in MeshIneBits
--- | ---
Mesh | A project, included **Model**, **Layer**s, **Bit**s, etc.
Model | A STL (StereoLithography) model imported into **Mesh**. Served as skeleton to fill **Bit**s in layer by layer.
Slice (n) | The 2D projection of **Model** onto a horizontal plane at an altitude fixed.
Layer | A horizontal cut of **Model**, construct from a **Slice**. We need to fill **Bit**s into it.
Bit | A parallelepiped (in wood). Principal unit to build the **Mesh**. Later, when we say **Bit**, we usually reference to its 2D representation (**Bit2D**)
Bit2D | A 2D presentation of **Bit**. Used to indicate how we can fill a **Layer**. 
Bit3D | 3D construction of **Bit2D**.
Lift point | A circle where the suction cup will pick up the **Bit**.
Suction cup diameter | Diameter of suction cup. Also diameter of **Lift Point**.
Irregular bit | A **Bit** which does not have enough surface area for the **Lift Point**, therefore can not be produce.
Cut paths | The path to cut away the bit's unneccessary part.
Template/Pattern | Algorithm to automatically fill a **Layer**.
Slice (v)| Divide the **Model** into multiple empty **Layer**. 
Pave | Fill the **Bit** into the **Layer**, following the chosen **Pattern**.
Optimize | Eliminate the **Irregular Bit** by using a strategy consisiting in replacing it or an other with either a half or a quarter of bit, and/or reorganizing the surrounding ones.
Export XML | Export the printing instructions.

## Interface

![MeshIneBits interface explained](images/InterfaceExplained.png)

### Menu bar
Contains several vital fonctionalities.

![Menu](images/MenuBar.png)

#### File

* _<img src="images/mesh-new.png" width=20> New Mesh_: Import a STL file to create new Mesh.
* _<img src="images/mesh-open.png" width=20> Open Mesh_: Reopen a project.
* _<img src="images/mesh-save.png" width=20> Save Mesh_: Save the current project.
* _<img src="images/gears.png" width=20> Configuration_: Configurate printer, impression and workspace.
* _Exit_: Close the window.

#### Help
* _<img src="images/manual.png" width=20> Manual_: Help file.
* _<img src="images/info-circle.png" width=20> About_: Informations about MeshIneBits.

### Toolbar
Contains all important fonctionalities. Each button have different tooltip text, indicating its role. Some of them have key shortcuts.

#### The horizontal toolbar groups up what we need for the whole Mesh.

![Toolbar Mesh](images/toolbar-1.png)

* _<img src="images/mesh-new.png" width=20> New Mesh_: Import a STL file to create new Mesh.
* _<img src="images/mesh-open.png" width=20> Open Mesh_: Reopen a project.
* _<img src="images/mesh-save.png" width=20> Save Mesh_: Save the current project.
* _<img src="images/mesh-slice.png" width=20> Slice Mesh_: Slice the current Mesh.
* _<img src="images/mesh-pave.png" width=20> Pave Mesh_: Pave the whole current Mesh with a Pattern.
* _<img src="images/mesh-optimize.png" width=20> Optimize Mesh_: Automatically optimize the whole current Mesh.
* _<img src="images/mesh-schedule.png" width=20> Schedule Mesh_: Schedule printing instructions.
* _<img src="images/xml-export.png" width=20> Export XML_: Exporting printing instructions.
* _<img src="images/gears.png" width=20> Configuration_: Configurate printer, impression and workspace.
* _<img src="images/view-3D.png" width=20> 3D View_: Open a 3D view window for both Model and Bits.
* _<img src="images/layer-border-toggle.png" width=20> Show/Hide layer border_
* _<img src="images/bit-irregular-toggle.png" width=20> Show/Hide Irregular Bits_
* _<img src="images/bit-cutpath-toggle.png" width=20> Show/Hide Cut Paths_
* _<img src="images/bit-liftpoint-toggle.png" width=20> Show/Hide Lift Points_
* _<img src="images/layer-below.png" width=20> Show/Hide Previous Layer_

#### The vertical toolbar groups up what we need for a Layer

![Toolbar Layer](images/toolbar-2.png)

* _<img src="images/layer-pave.png" width=20> Pave Layer_: Apply a Pattern (maybe different from global choice) for the current Layer.
* _<img src="images/layer-region.png" width=20> Pave Region_: Apply a Pattern (maybe different from global and layer choice) for certain selected region on the current Layer.
* _<img src="images/layer-fill.png" width=20> Fill_: Apply a Pattern (maybe different from global and layer choice) for the left space on the current Layer.
* _<img src="images/layer-optimize.png" width=20> Optimize Layer_: Run the implemented algorithm in the chosen Pattern (of this Layer) in order to automatically optimize the current Layer.
* _<img src="images/bit-new.png" width=20> New Bit_: Add new Bit into current Layer.
* _<img src="images/bit-half-length.png" width=20> Half Length_: Replace selected bits with new bits whose length is half of normal.
* _<img src="images/bit-half-width.png" width=20> Half Width_: Replace selected bits with new bits whose width is half of normal.
* _<img src="images/bit-quart.png" width=20> Bit Quart_: Replace selected bits with new bits whose width and length are half of normal.
* _<img src="images/bit-delete.png" width=20> Delete Bit_: Remove selected bits.
* _<img src="images/bit-restore.png" width=20> Restore Bit_: Replace selected bits with new bits whose width and length are normal.

### View

![View part](images/view.png)

The view show us the result of slicing and pavement of each layer in 2D.

You can zoom in/out with the bottom slide bar or by rolling the middle mouse button.

Click and drag the figure to move around.

Navigate to a layer/slice with the left slide or by _right click + rolling middle mouse button_.

_**Control bits after paving**_: Clicking on a bit will call up 4 arrows on its edges, which allows to freely move this bit around.

**Note**: If the bit is moved out of border of layer (slice), it will be removed _permanently_.

When adding new bits, you can rotate the prevision of bit (to choose new angle) with CTRL + scrolling mouse.

### Status bar

Display what MeshIneBits is doing and its progress. Sometimes it shows errors encountered.