# What is a YoComposite?
A `YoComposite` is an abstract data structure composed of several `YoVariable`s, for more information on `YoVariable`s <a href="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/YoVariable">YoVariable wiki</a>, which can represent a more complex type of data such as a 2D or 3D point.

`YoComposite`s are searched using a search pattern. A pattern has a name and a set of component identifiers. Following the example of a 3D point, the pattern would be defined as follows:
- name: _Point3D_
- component identifiers: _x_, _y_, and _z_.

Using this pattern, SCS 2 can then search throughout all the control variables and construct all `YoComposite` matching the definition of _Point3D_, allowing then direct interaction with 3D points rather than with their coordinates.

By default, SCS 2 defines a small set of predefined patterns that are:
- _YoTuple2D_ representing a 2D point/vectors. Component identifiers: _x_, and _y_.
- _YoTuple3D_ representing a 3D point/vectors. Component identifiers: _x_, _y_, and _z_.
- _YoQuaternion_ representing a quaternion. Component identifiers: _qx_, _qy_, _qz_, and _qs_.
- _YoYawPitchRoll_ representing an orientation described as the yaw, pitch and roll angles. Component identifiers: _yaw_, _pitch_, and _roll_.

The use of `YoComposite`s instead of `YoVariable`s when searching control variables reduces the size of the search result.

Search example when searching for `YoVariable`s:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/SearchYoVariable_1.png" alt="YoVariable search example" width="500"/></div>

Same keywords but searching for `YoTuple3D`s:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/SearchYoTuple3D_1.png" alt="YoTuple3D search example" width="500"/></div>