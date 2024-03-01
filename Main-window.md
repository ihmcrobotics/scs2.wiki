# SCS2 Charts Tutorial

This page is a summary of the following tutorial video: [General Controls with Nadia](https://drive.google.com/file/d/1GMKtoI3Tn10nUml-v3PLI6UKrh9Q5S3U/view?usp=drive_link)


## Introduction
This tutorial covers the general controls for SCS2, focusing on charts without going too deep into details. The examples use a log loaded of Nadia, but the controls apply to remote visualization, logs, or simulations alike.

## Getting Started with Data Buffer
- **Enable Yo Fuzzy Search**: Allows saving GUI configurations for later use. Example: exporting a graph setup for future loading. Note that Fuzzy Search adds robustness to variable name changes but is disabled by default to save time during variable matching.
  - ![Enable_YoFuzzy_Search_Example](https://github.com/ihmcrobotics/simulation-construction-set-2/assets/15932806/63c01a8f-f078-4866-be45-16648f45e3b2)
Enable Physio Search example.

- **Internal Variables of SCS2**: Mostly useful during simulations to show SCS2's internal variables.
- **Number Precision**: Controls the precision of numbers displayed in charts, specifically the number of decimals.
  - ![Adjusting_Number_Precision](https://github.com/ihmcrobotics/simulation-construction-set-2/assets/15932806/cda49c52-14cb-4659-abb3-d8cd5505a63a) Adjusting Number Precision.

- **Record Tick Period & Buffer Size**: Adjusts sample frequency and internal buffer size, affecting how many data points can be loaded and displayed.
  - ![Record_Tick_Period_Adjustment](https://github.com/ihmcrobotics/simulation-construction-set-2/assets/15932806/ce304dcb-6d6d-4d9c-8bda-01103c131d94) Record Tick Period adjustment.

## Advanced Controls
- **Flush Buffer & Crop In/Out**: Manages data of interest within specified endpoints, allowing for data outside the in and out points to be discarded.
  - *Placeholder for screenshot*: Flush Buffer and Crop In/Out.

- **Composite Charts**: (Brief mention, detailed explanation reserved for a separate video.)
- **Loading and Saving Chart Configurations**: Discusses how to manage chart settings for ease of reuse.
- **Your Graphics (3D/2D)**: Explains how graphics backed by variables can dynamically update. Example: a vector representing force through a leg.
  - ![Your_Graphics_Example](https://github.com/ihmcrobotics/simulation-construction-set-2/assets/15932806/12f723d9-3fbf-42d7-a541-ab2538aa947c) Your Graphics example.

## Additional Features
- **Overhead Plotter & Slider Boards**: Offers a top-down view of the robot and virtual slider boards for controlling input variables like gains or desired positions.
  - ![Overhead_Plotter_and_Slider_Boards](https://github.com/ihmcrobotics/simulation-construction-set-2/assets/15932806/c09fe5be-4e9c-4fbe-86d7-1974789f7617) Overhead Plotter and Slider Boards.

- **Camera Controls**: Detailed instructions on camera manipulation for optimal visualization, including orbital control, translation, and zoom functionalities.
  - ![Camera_Controls](https://github.com/ihmcrobotics/simulation-construction-set-2/assets/15932806/cdb0252e-37bb-4890-a6b5-c148fb1271e2) Camera Controls.

- **Help Menu & About Section**: Keeps users up to date with the latest release of SCS2.

## Conclusion
This overview provides a foundation for using SCS2's chart features effectively. Stay tuned for more detailed tutorials on specific functionalities.

