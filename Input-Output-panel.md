The upper section of the [[analysis pane]] allows the user to specify the input .[[ETA files]] and the output directory for the results.

### Subject .ETAs
In this section, one specifies the .[[ETA files]] on which the chosen analysis should be run. *Notice that only .ETA files can be loaded*. To convert .EDF file(s) to .ETA file(s), please consult the [[Multiple Data Files Per Subject Packaging Pane]] or [[Single Data File Per Subject Packaging Pane]].
- To add a file or files to the panel, press the folder icon to the left of the panel. Multiple files can be added at once.
![image](https://github.com/shlomitya/eye-tracker-analyzer/assets/96313463/322e1de9-08af-4079-876c-0480a0d4f05a)
- To remove a file from the list, select the file or files you wish to remove and press on the red X icon to the left of the panel. Multiple files can be selected by holding the shift or ctrl buttons while clicking on the files.
![image](https://github.com/shlomitya/eye-tracker-analyzer/assets/96313463/a2915dc3-696c-4268-bed2-6216a95b5079)

### Analysis output folder
Through this control, you should specify the directory unto which all analysis outputs will be saved.
To choose a folder, press the 'Browse' button. The full path of the selected output folder will appear inside the box to the left of the button. In case the folder already includes output from a previous analysis, you will be prompted to agree to override the previous results or to cancel and choose a different folder.
![image](https://github.com/shlomitya/eye-tracker-analyzer/assets/96313463/012f9077-6f03-4480-83a8-be7697f21f94)

When two or more .ETA files are loaded, the 'Create Individual Analysis Structs' tickbox becomes visible. Clicking on it will generate a [MATLAB analysis struct](https://github.com/coriumgit/eye-tracker-analyzer/wiki/Output#matlab-analysis-structs) from each individual .ETA file instead of aggregating their results into a single one.

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/ac80ed3b-6eec-479c-8f03-2f293834baf6)
