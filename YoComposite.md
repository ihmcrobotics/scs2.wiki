# What is a YoComposite?
A `YoComposite` is an abstract data structure composed of several `YoVariable`s, for more information on `YoVariable`s <a href="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/YoVariable">YoVariable wiki</a>, which can represent a more complex type of data such as a 2D or 3D point.

A `YoComposite` is attributed a name and a pattern, following the example of a 3D point composite, the name would be _Point3D_ and the pattern would be: _x_, _y_, and _z_. Using the pattern, SCS 2 can then search throughout all the control variables to retrieve any set of `YoVariable`s that represents a _Point3D_, allowing then direct interaction with a point rather than its coordinates.

By default, SCS 2 defines a small set of predefined `YoComposite`s that are:
- _YoTuple2D_ representing any 2D points and vectors. It uses the following pattern: _x_, and _y_.
- _YoTuple3D_ representing any 3D points and vectors. It uses the following pattern: _x_, _y_, _z_.
- _YoQuaternion_ representing any unit-length quaternion. It uses the following pattern: _qx_, _qy_, _qz_, and _qs_.
- _YoYawPitchRoll_ representing any orientation described as the yaw, pitch- and roll angles. It uses the following pattern: _yaw_, _pitch_, and _roll_.

The use of `YoComposite`s instead of `YoVariable`s when searching control variables greatly reduces the size of the search result.

Search example when searching for `YoVariable`s:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/SearchYoVariable_1.png" alt="YoVariable search example" width="500"/></div>

Same keywords but searching for `YoTuple3D`s:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/SearchYoTuple3D_1.png" alt="YoTuple3D search example" width="500"/></div>

This optional feature, when enables, consider `YoComposite`s that have their components registered across multiple `YoVariableRegistry`s. This feature however is more computationally expensive especially for composites with a few identifiers which is why it is disabled by default.

# Additional features available with `YoComposite`
In addition to enable searching for composites, a `YoComposite` can also declare a preferred chart configuration that simplifies the process of plotting multiple `YoVariable`s.
Going back to our example with the spine composite for Atlas, open the composite editor dialog and add a preferred chart configuration:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/Create_SpineYoComposite_9.png" alt="Add chart configuration" width="500"/></div>

Let's name this first configuration "Horizontal":
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/Create_SpineYoComposite_10.png" alt="Name configuration" width="500"/></div>

Modify the column field for each component as follows:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/Create_SpineYoComposite_11.png" alt="Set column fields" width="500"/></div>

Now save the modifications and close the editor. Create 3 charts:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/Create_SpineYoComposite_12.png" alt="Create 3 charts" width="500"/></div>

Search for any spine composite, then drag and drop a composite in the first chart:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/Create_SpineYoComposite_13.gif" alt="Create 3 charts" width="700"/></div>

Additional preferred configurations can be added to the same `YoComposite` in which case when plotting the composite a popup window will request which configuration to use:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/Create_SpineYoComposite_14.gif" alt="Additional chart configurations" width="700"/></div>

# Save/Load `YoComposite`
Upon closing the application, SCS 2 will automatically saves your custom `YoComposite` patterns such that the next time a session for the same robot and same controller is opened, they are automatically loaded. You can find the save file in: `/home/SCS2/Configurations/RobotName/ControllerName/YoComposite.scs2.yoComposite`.

However, if desired, `YoComposite` patterns can be loaded/saved at any moment:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/SaveYoCompositePatterns_1.png" alt="Save YoComposite patterns" width="500"/></div>
