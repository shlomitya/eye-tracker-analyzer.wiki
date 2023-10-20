EyeTrackerAnalyzer consists of 4 GUI (graphical user interface) pages. The first and main page is used to initiate the analysis. The rest of the pages are used in order to produce the native .[[ETA files]] the toolbox uses from .EDF files, and to convert between .ETA or .EDF file formats to .mat format. Please visit the individual pages for further information.

The different pages can be navigated within the GUI via the Action drop-down menu at the upper-left corner.

![image](https://github.com/shlomitya/eye-tracker-analyzer/assets/96313463/2223ad12-843e-47c0-8955-94c6645d8080)

1. [[Analysis Pane]] - The main page, through which .[[ETA files]] are loaded and segmented, and further analysis is performed.

![image](https://github.com/shlomitya/eye-tracker-analyzer/assets/96313463/3bdb40ff-3034-4a6a-8a71-c634f529b2ae)

2. [[Multiple Data Files Per Subject Packaging Pane]] - Allows aggregating multiple raw eye-tracker data files (.EDF or .mat format) into a single .ETA file.

![image](https://user-images.githubusercontent.com/96313463/236443666-40139998-85c3-4d06-8483-53dcdfedfdd7.png)

3. [[Single Data File Per Subject Packaging Pane]] - Allows reading a folder containing raw eye-tracking data file(s) (.EDF or .mat format) and generating a single .ETA file per file read.

![image](https://user-images.githubusercontent.com/96313463/236443935-a8b6fd9d-64f6-42dd-9652-3ccc0b3522a3.png)

4. [[Extract Eye Data As .MAT Pane]] - Converts the raw eye tracking data from an .EDF file or a .ETA file into a MATLAB structure stored in a .mat file.

![image](https://user-images.githubusercontent.com/96313463/236444375-168abfed-0cea-438b-ab3c-17b400780400.png)
