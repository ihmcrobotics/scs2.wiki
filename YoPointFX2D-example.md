Let's create a new point that highlights position of the center of mass. Start by clicking _Add..._:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoGraphic_3.png" alt="Add YoGraphic" width="500"/></div>

In the new dialog window, select _YoPointFX2D_:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoPointFX2D_1.png" alt="New YoPointFX2D" width="500"/></div>

Let's name the new graphic "Center of Mass":
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoPointFX2D_2.png" alt="Name YoPointFX2D" width="500"/></div>

Click Create. A new editor becomes available on the right side while a new blue point appears in the 2D view:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoPointFX2D_3.png" alt="Create YoPointFX2D" width="500"/></div>

To show the 2D click _Overhead Plotter_ in the _YoGraphic_ menu:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/ShowOverheadPlotter_1.png" alt="Show overhead plotter" width="500"/></div>

Note the presence of a check mark <img src="https://github.com/ihmcrobotics/simulation-construction-set-2/blob/master/src/session-visualizer/resources/icons/valid-icon.png" alt="Check mark" width="20"/> for most fields. This helps identifying whether a field is properly filled or not, in which case the check mark becomes <img src="https://github.com/ihmcrobotics/simulation-construction-set-2/blob/master/src/session-visualizer/resources/icons/invalid-icon.png" alt="Check mark" width="20"/>. A new `YoGraphic` cannot be saved until all check marks are green.

Let's link the position of the point to the x and y coordinates of the center of mass. In the _Search Position_ look for "estimatedCenterOfMassPosition" and press Enter, the editor should be updated as follows:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoPointFX2D_4.png" alt="Set position" width="500"/></div>

Let's modify the properties of the point:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoPointFX2D_5.png" alt="Set position" width="500"/></div>

After saving this new `YoGraphic`, the point in the 2D view tracks the position of the center of mass:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoGraphics/CreateYoPointFX2D_6.gif" alt="Set position" width="500"/></div>