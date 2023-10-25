Pressing the "Extract and analyze data" button on the [[analysis pane]] will open a pop-up window in which the analysis parameters and options can be inserted. This window can be broken down into the following parts:
- [Analysis options](https://github.com/shlomitya/eye-tracker-analyzer/wiki/Eye-Movements-Analysis-Dialogue#analysis-options)
- [Analysis parameters panel](https://github.com/shlomitya/eye-tracker-analyzer/wiki/Eye-Movements-Analysis-Dialogue#Analysis-parameters-panel)
- [Other options](https://github.com/shlomitya/eye-tracker-analyzer/wiki/Eye-Movements-Analysis-Dialogue#other-options)
- [Save & load parameters buttons](https://github.com/shlomitya/eye-tracker-analyzer/wiki/Eye-Movements-Analysis-Dialogue#save--load-parameters-buttons)
- [Start and cancel analysis buttons](https://github.com/shlomitya/eye-tracker-analyzer/wiki/Eye-Movements-Analysis-Dialogue#start-and-cancel-analysis-buttons)

### Analysis options
The leftmost column contains several tick boxes that control which analysis will be performed, and which output will be generated.
- *Extract saccade rate* - Checking this tick box will extract saccade onsets as a function of time and will produce a figure depicting the results. Different conditions (as defined by triggers) will be plotted as separate lines. If 'Plot individual figures' is ticked, a saccade-rate plot will be generated for each .ETA file loaded, and the resulting figure will be saved as 'microsaccades_rate.fig' under the subject's folder. If 'Plot group figures' is ticked, the saccade rates of all participants will be aggregated into a single graph. 
  - *Smoothing window length [ms]* - The resulting saccade rate figure is smoothed via a running boxcar whose length is controlled via the value inserted in this textbox. The inputted value is inserted in ms and is converted by the toolbox into samples (while taking into account the sampling rate). *Notice:* in order to perform the smoothing, a total of (boxcar length/2) ms of data from the beginning and end of the trace will be omitted
- *Extract saccade amplitudes* - Checking this tick box will extract saccade amplitude (in visual degrees) and will produce two polar figures of saccade amplitudes by directions, one by condition (trigger) and one across all conditions, along with a barplot of detected saccade amplitudes by frequency. If 'Plot individual figures' is ticked, all these plots will be generated for each .ETA file loaded, and will be saved as 'amplitudes_by_condition.fig', 'amplitudes.fig', and 'amplitude_hist.fig', respectively, under each subject's folder. If 'Plot group figures' is ticked, the saccade amplitudes of all participants will be aggregated into single graphs. 
- *Extract saccade directions* - Checking this tick box will extract saccade polar directions (radians) and will produce two roses plots of saccade directions by frequency, one by condition (trigger) and one across all conditions. If 'Plot individual figures' is ticked, the plots will be generated for each .ETA file loaded and saved as 'directions_by_conditions.fig' and 'directions.fig', respectively, under each subject's folder. If 'Plot group figures' is ticked, the saccade directions of all participants will be aggregated into single graphs. 
- *Extract main sequence* - Checking this tick box will produce scatter plots of log saccade amplitude by log saccade velocity, known as saccade main sequence (see [Zuber et al., 1965](https://doi.org/10.1126/science.150.3702.1459)), as well as calculating the Pearson correlation between the two. Two such plots will be created: one by condition (trigger) and one across all conditions. If 'Plot individual figures' is ticked, the plots will be generated for each .ETA file loaded and saved as 'main_sequence_by_condition.fig' and 'main_sequence.fig', respectively, under each subject's folder. If 'Plot group figures' is ticked, the saccade amplitudes and saccade velocities of all participants will be aggregated to produce the main sequence plots.
- *Extract pupil size* - Checking this tick box will extract sample-by-sample pupil size data (binocularly or monocularly, see [Other options](https://github.com/shlomitya/eye-tracker-analyzer/wiki/Eye-Movements-Analysis-Dialogue#other-options)) for each trial. The extract pupil size measurement (diameter or area) is determined according to the settings used during recording. No figures are produced by this option at this time.
- *Plot individual figures* - Generates a figure of each of the above analysis options for each .ETA file loaded. Graphs will be saved under each subject's folder.
- *Plot group figures* - When two or more .ETA files are loaded, checking this tick box will average the measurements across participants and produce group-level output graphs.

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/9ecc091c-6a7a-44d3-b6cd-3b8b065b17c2)


### Analysis parameters panel
The middle column includes parameters that control the saccade detection algorithm.
- *Max saccade amplitude [deg]* - Saccades detected whose amplitude falls above this threshold will be discarded. Can be any positive value. Default value set to 1 visual degree (to exclude macrosaccades).
- *Min saccade amplitude [deg]* - Saccades detected whose amplitude falls above this threshold will be discarded. Can be any positive value. Default value set to 0.1 visual degrees.
- *Velocity threshold [deg/ms]* - The number of deviations from the median velocity a sample should be to be considered a saccade. See λ parameter in [Engbert & Kligl (2003)](https://doi.org/10.1016/S0042-6989(03)00084-1). Default value set to 6 visual degrees/ms.
- *Min inter-saccade duration [ms]* - The minimum time permissible between detected saccade offset to the next detected saccade onset. If two or more saccades are detected during this period, only the largest will be selected. This parameter allows controlling for corrective saccades following over- and under-shoots. Value to be inserted in ms, and will be converted to samples by the toolbox. Default value set to 50 ms.
- *Min saccade duration [ms]* - The number of consecutive samples (converted from ms) that need to fall above the velocity threshold in order to be considered a saccade. See minimal duration parameter in [Engbert & Kligl (2003)](https://doi.org/10.1016/S0042-6989(03)00084-1). Default value set to 6 ms.
- *Lowpass filter [Hz]* - the frequency cuttoff for the zero-phase Butterworth lowpass filter that is applied to the data. Filtering helps to reduce high-frequency noise that affects gaze velocity and can obscure saccades. Default set to 60 Hz.

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/b38af56d-7ac2-4540-9678-1853705fd110)

### Other options
The rightmost column contains additional options related to pre-processing and extraction:
- *Saccade detection* - Controls whether detection is performed binocularly (default), or monocularly (right or left eye only). If binocular detection is selected but the data was recorded monocularly, the toolbox will alert and automatically switch to monocular detection itself. When using binocular detection, only binocular saccades (samples that were detected as saccades by both eyes) are included in the output. *Note:* for best performance, it is recommended to record and analyze eye movements binocularly. Default value set to binocular.
- *Blink detection algorithm* - controls which algorithm is used in order to detect blinks.
  - *SR Research* - Relies on the Blink messages as flagged by Eyelink's blink detection algorithm. Should be used together with blink delta in order to remove the blink artefacts that occur before and after the pupil is fully occluded. Default value.
  - *Pupil-Based* - Performs blin detection based on pupil velocity. This algorithm allows detecting the onset and offset of the blink before the pupil is fully occluded, thus removing the blink artefact without needing to use the blink delta. See [Hershman et al. (2018)](https://doi.org/10.3758/s13428-017-1008-1).
  - *Both* - combines the two algorithms, such that a sample is removed if it is included within a blink detected by either algorithm.
- *Blink delta [ms]* - the duration to remove before blink onset and after blink offset. The blink delta is necessary in order to remove the blink artefacts, which induce a change in the pupil's velocity that can be erroneously flagged as a saccadic movement by the detection algorithm. Value is set in ms and is converted by the toolbox to samples. Default value set to 200 ms.
- *Perform visual data inspection* - Checking this tick box will open the [[Data Inspector]] GUI after pre-processing and saccade detection are complete. Default value set to true.
  - *Data inspection display range [std from mean]* - The default range (in standard deviations of visual degrees from the mean) to set the horizontal and vertical components of the data inspection GUI. Setting a constant range allows different trials and participants to be comparable. Since this range may not fit every trial and participant, it can be overridden within the data inspection GUI. Default value set to 2.2 std from the mean.

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/ad4bfe80-485c-44cc-b222-6aaca77d9419)

### Save & load parameters buttons
Saves or loads the detection parameters and options, along with the trigger and segmentation parameters from the [[data segmentation panel]], into an analysis parameter file (.ap file), which is independent of any .ETA files are currently loaded.
- *Save Parameters* - Saves the current parameters into a new .ap file.
- *Load Parameters* - Loads parameters from a previously saved .ap file.

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/a134c73e-4e11-4644-94a5-7e37f483fa34)

### Start and cancel analysis buttons
- *Go* button - Starts the eye movement analysis. A window containing a progress bar and information will pop up once pressed.
- *Cancel* button - Closes the eye movement analysis dialogue and returns to the [[analysis pane]].

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/08211e22-2eba-47d8-a6bc-af7428cca201)