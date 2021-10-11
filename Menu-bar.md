This page summarizes the controls available in the menu bar:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/GUIControls/MenuControls_1.png" alt="Menu bar" width="400"/></div>

### File
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/GUIControls/MenuControls_2.png" alt="File menu" width="150"/></div>

- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/camera.png" alt="Snapshot icon" width="25"/>: Take a snapshot of the GUI.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/video-camera.png" alt="Export video icon" width="25"/>: Capture a video of the 3D view.
- <img src="https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/128/folder-open-o.png" alt="Load configuration icon" width="25"/>: Load a previously saved configuration of the GUI.
- <img src="https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/128/folder-open-o.png" alt="Load default configuration icon" width="25"/>: Load the default of the GUI.
- <img src="https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/128/floppy-o.png" alt="Save configuration icon" width="25"/>: Save the current GUI configuration to file.
- <img src="https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/128/floppy-o.png" alt="Save default configuration icon" width="25"/>: Save the current GUI configuration as the default configuration. The default configuration is automatically loaded at startup.
- <img src="https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/128/upload.png" alt="Export data" width="25"/>: Exports data to file.
- <img src="https://github.com/Rush/Font-Awesome-SVG-PNG/blob/master/black/png/128/download.png" alt="Import data" width="25"/>: Imports data previously exported.
- <img src="https://upload.wikimedia.org/wikipedia/commons/c/ce/Octicons-sign-in.svg" alt="Exit icon" width="25"/>: Close the application.

### Session
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/GUIControls/MenuControls_3.png" alt="Session menu" width="150"/></div>

- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/wifi.png" alt="Remote session icon" width="25"/>: Opens a new dialog with new controls to start/stop a remote session.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/server.png" alt="Log session icon" width="25"/>: Opens a new dialog with new controls to start/stop a log session.

### Run
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/GUIControls/MenuControls_4.png" alt="Run menu" width="150"/></div>

- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/gears.png" alt="Run icon" width="25"/>: Starts running the current session. The result is dependent on the type of the active session: simulation: start simulating, remote: connect to the server, log: start reading log file.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/play-circle.png" alt="Playback icon" width="25"/>: Playback the buffered data. The playback loops back to the inpoint when reaching the outpoint.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/pause-circle.png" alt="Pause icon" width="25"/>: Pause the current session.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/angle-double-left.png" alt="Go to inpoint icon" width="25"/>: Sets the current index to inpoint.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/angle-double-right.png" alt="Go to outpoint icon" width="25"/>: Sets the current index to outpoint.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/step-backward.png" alt="Set inpoint icon" width="25"/>: Sets the inpoint to be at the current index.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/step-forward.png" alt="Set outpoint icon" width="25"/>: Sets the outpoint to be at the current index.
- _Run at real-time rate_: Enforce a running session to run no faster than real-time. This option is unavailable with remote session as the server drives the rate at which the session runs.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/tachometer.png" alt="Playback real-time rate icon" width="25"/>: Indicate the speed at which to play back the buffered data as a factor of real-time rate.

### Data Buffer
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/GUIControls/MenuControls_5.png" alt="Data Buffer menu" width="150"/></div>

- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/crop.png" alt="Crop data buffer icon" width="25"/>: Crop the buffer to retain only the data with the in and out points.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/erase.png" alt="Flush old buffer icon" width="25"/>: Thoroughly erase buffer data that is outside of the active range, i.e. outside the bounds defined by the current in-point and out-point indices.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/tachometer.png" alt="Resize data buffer icon" width="25"/>: Resize the buffer conserving if possible the current data stored.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/filter.png" alt="Record tick period icon" width="25"/>: Sets the period at which data is to be recorded in the buffer. The period is defined in number of session tick, e.g. a value of 2 will result in recording only every other tick, so recording only half the data over time.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/numeric.png" alt="Number precision icon" width="25"/>: Defines the displayed precision in the GUI for double values. A value of 3 indicates that 3 digits after the decimal should be displayed.

### YoComposite
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/GUIControls/MenuControls_6.png" alt="Data Buffer menu" width="150"/></div>

- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/folder-open-o.png" alt="Load icon" width="25"/>: Load `YoComposite` patterns from a _*.scs2.yoComposite_ file.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/floppy-o.png" alt="Save icon" width="25"/>: Save current `YoComposite` patterns to a _*.scs2.yoComposite_ file.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/refresh.png" alt="Refresh icon" width="25"/>: Refresh the `YoComposite` using the current patterns.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/edit.png" alt="Properties icon" width="25"/>: Open the `YoComposite` pattern editor.

### YoChart
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/GUIControls/MenuControls_7.png" alt="Data Buffer menu" width="150"/></div>

- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/folder-open-o.png" alt="Load icon" width="25"/>: Load a chart group configuration from a _*.scs2.chart_ file in the current window.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/floppy-o.png" alt="Save icon" width="25"/>: Save the current chart group configuration from the current window to a _*.scs2.chart_ file.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/share-square-o.png" alt="New chart window" width="25"/>: Open a new window for displaying additional charts.

### YoGraphic
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/GUIControls/MenuControls_8.png" alt="Data Buffer menu" width="150"/></div>

- _Overhead Plotter_: Toggle the plotter 2D where `YoGraphicFX2D`s are displayed.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/folder-open-o.png" alt="Load icon" width="25"/>: Load `YoGraphic`s from a _*.scs2.yoGraphic_ file.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/floppy-o.png" alt="Save icon" width="25"/>: Save the current `YoGraphic`s to a _*.scs2.yoGraphic_ file.
- <img src="https://github.com/encharm/Font-Awesome-SVG-PNG/blob/master/black/png/128/edit.png" alt="Properties icon" width="25"/>: Open the `YoGraphic` pattern editor.