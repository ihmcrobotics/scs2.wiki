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

# Save/Load `YoComposite`
Upon closing the application, SCS 2 will automatically saves your custom `YoComposite` patterns such that the next time a session for the same robot and same controller is opened, they are automatically loaded. You can find the save file in: `/home/SCS2/Configurations/RobotName/ControllerName/YoComposite.scs2.yoComposite`.

However, if desired, `YoComposite` patterns can be loaded/saved at any moment:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/SaveYoCompositePatterns_1.png" alt="Save YoComposite patterns" width="500"/></div>
