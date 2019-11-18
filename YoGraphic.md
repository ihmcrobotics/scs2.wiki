# What is a `YoGraphic`?
A `YoGraphic` is a 2D or 3D graphic which properties are linked to `YoVariable`s, i.e. they change as the values of the `YoVariable`s they're linked to change.

They can be used for instance to observe points or vectors moving in space:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/YoGraphicsExample_1.gif" alt="YoGraphic example" width="700"/></div>

# How to create a `YoGraphic`:
SCS 2 comes an editor for creating new `YoGraphic`s accessible from the menu:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoGraphic_1.png" alt="YoGraphic editor menu item" width="500"/></div>
This open the following dialog:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoGraphic_2.png" alt="YoGraphic editor" width="500"/></div>

Let's create a new force vector for the right foot. Start by clicking _Add..._:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoGraphic_3.png" alt="Add YoVariable" width="500"/></div>
In the new dialog, select _YoArrowFX3D_:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoGraphic_4.png" alt="Select YoArrowFX3D" width="500"/></div>
Let's name the new graphic "Right foot force":
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoGraphic_5.png" alt="Select YoArrowFX3D" width="500"/></div>
Click _Create_. A new editor becomes available on the right side while a new blue arrow appears in the 3D view:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoGraphic_6.png" alt="Select YoArrowFX3D" width="700"/></div>

Note the presence of a check mark <img src="https://github.com/ihmcrobotics/simulation-construction-set-2/blob/master/src/session-visualizer/resources/icons/valid-icon.png" alt="Check mark" width="20"/> for most fields. This helps identifying whether a field is properly filled or not, in which case the check mark becomes <img src="https://github.com/ihmcrobotics/simulation-construction-set-2/blob/master/src/session-visualizer/resources/icons/invalid-icon.png" alt="Check mark" width="20"/>