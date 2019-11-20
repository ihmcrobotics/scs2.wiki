To start a log session, go to the _Session_ menu and click _Start log session..._:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/Sessions/LogSession_1.png" alt="Start log session menu item" width="700"/></div>

A new dialog opens:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/Sessions/LogSession_2.png" alt="Log session dialog" width="700"/></div>

Click on _Open session.._ to open a file explorer. A log session will automatically start when opening a log file:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/Sessions/LogSession_3.gif" alt="Loading log" width="700"/></div>

Once the session started, the dialog becomes as follows:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/Sessions/LogSession_5.png" alt="New dialog controls" width="700"/></div>

The dialog offers the following additional functionalities:
<ol>
  <li>Controls to either open a new log or terminate the current session.
  <li>Information about the current: name of the log (usually the name of the controller that was running), the date when the log was created, the location of the log.
  <li>Controls for cropping the current log, see below.
  <li>Slider to perform quick scrubbing through the log data.
  <li>Thumbnails of the videos recorded with the log. Double-click on any thumbnail to get the video feed in a separate window:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/Sessions/LogSession_6.gif" alt="Opening video feed" width="700"/></div>
</ol>

To starts loading thoroughly a portion of a log, position the slider in the log dialog at the start of the portion of interest, then click the simulate button in the main window:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/Sessions/LogSession_7.gif" alt="Reading log" width="700"/></div>

Logs are usually quite long and only a small portion of the data is of interest. That is where cropping comes in handy. To crop a log, enable the controls in the log dialog, then position the new trim markers to the start and end of the region of interest, finally click _Crop & Export_:
<div><img src="https://github.com/ihmcrobotics/simulation-construction-set-2/wiki/images/Sessions/LogSession_8.gif" alt="Cropping log" width="700"/></div>

A new log is written in the selected destination folder with only the data and video located in between the trim markers.
