On the left of the [[Data Inspector]] are two panels depicting the vertical (upper panel) and horizontal (lower panel) eye positions over time in the current segment.

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/2a2bbfde-abbf-4519-959d-f45f344ee60d)

The eye positions in each panel are depicted in visual angles and are mean-centred (depicted as the horizontal dashed line around zero). The range in visual angles of the y-axis is set as a factor of X standard deviations from the grand mean (across segments) and is controlled via the ['Data Inspection Display Range' option](https://github.com/coriumgit/eye-tracker-analyzer/wiki/Eye-Movements-Analysis-Dialogue#other-options) within the eye movement analysis dialogue. The time on the x-axis is depicted in ms and is locked to the onset trigger. Each eye (when applicable) is plotted in a different colour, corresponding to the legend above the panel.

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/1ed57862-4e2c-4e00-b2cf-ab2886f0c4d1)

Segments of missing data (caused by either the loss of gaze data during recording or during a blink) are marked by dashed lines connecting to the eye traces. Note that this segment is inclusive of the [blink delta](https://github.com/coriumgit/eye-tracker-analyzer/wiki/Eye-Movements-Analysis-Dialogue#other-options) specified in the eye movement analysis dialogue.

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/de876021-86ce-48c1-b561-47a96ad2d322)

Segments coloured in green indicate saccades that were detected by the algorithm. These saccades could appear with a vertical component, a horizontal component, or both components.

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/ee192483-7035-4b9b-84e9-22a3ccc1906f)

Hovering with the mouse on a marked saccade will display a tooltip, indicating the saccade amplitude (in visual degrees) and peak eye velocity (in deg/ms).

![image](https://github.com/coriumgit/eye-tracker-analyzer/assets/96313463/82bc3d5e-8345-4fa1-aed1-f31ee9f02f53)
