At occasions, the components of a `YoComposite` are spread across multiple `YoVariableRegistry`s in which case the search engine needs to configured to widen the search.

In the `YoComposite` pattern editor, this features can be enabled:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/YoComposites/Create_SpineYoComposite_8.png" alt="Cross-registry checkbox" width="500"/></div>

Note that this feature increases the computational load for the search engine especially for composites with a few identifiers which is why it is disabled by default.