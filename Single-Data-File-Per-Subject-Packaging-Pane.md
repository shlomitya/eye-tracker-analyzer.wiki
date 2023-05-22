This pane enables the user to read a folder containing one or more raw eye-tracking data files (.EDF files, or .mat files converted through the [[extract eye data as .mat pane]]) and generate a single .ETA file for each (see [[ETA files]]). This option is useful to convert multiple individual files at the same time. In case several recordings or sessions are performed by a single participant, or in cases where a participant recording was abrupted and restarted in a different .EDF file, it is suggested to instead use the [[Multiple Data Files Per Subject Packaging Pane]].

### Adding and removing files and output folder
- To add files to the panel, press the Browser icon to the left of the panel. Multiple files can be added at one time.

![image](https://user-images.githubusercontent.com/96313463/236495598-e7119a95-02f9-4214-89d5-8dbc1f78fee5.png)

- To remove a file or files from the panel, select the files to be removed and click on the red X icon to the left of the panel. Multiple panels can be selected by holding the shift or ctrl buttons while clicking on files.

![image](https://user-images.githubusercontent.com/96313463/236495772-83574cb3-4b25-4b3a-9273-f222168bed5e.png)

- To select an output folder for the resulting .ETA files, press the 'Browse' button. The full path of the selected output folder will appear inside the box to the left of the button. The resulting .ETA file names will copy the filename used in the loaded .EDF or .mat files. **Notice**: any existing .ETA files containing the same names will be overwritten by the process.

![image](https://user-images.githubusercontent.com/96313463/236496373-86765733-002e-47ec-a2d8-752bdc0db390.png)


### Parameters and action buttons
At the bottom of the pane are one parameter and one action button:
- *Experiment screen's Pixels Per Visual Degree* - While the data in the eye-tracker is recorded in pixels, all spatial magnitudes in the toolbox are reported in visual degrees. In order to convert between pixels to visual degrees, one needs to specify the number of pixels per visual degree in this box. This value will be saved within the created .ETA file and will be used during analysis. For more information on converting pixels to visual degrees, please consult [SR Research information page on Visual Angle](https://www.sr-research.com/eye-tracking-blog/background/visual-angle/).

![image](https://user-images.githubusercontent.com/96313463/236495296-4406a027-2e17-4fae-b7a6-5d2b57c8c19d.png)

- *Create* button - pressing this button will initiate the creation of .ETA file(s) from the .EDF and/or .mat file selected. At least one .EDF or .mat file should be defined in the files panel and an output directory should be defined in order to click this button. A window containing a progress bar and information pop once pressed.

![image](https://user-images.githubusercontent.com/96313463/236495139-d7cd714b-7b24-4181-81a2-db605a3aeffe.png)

