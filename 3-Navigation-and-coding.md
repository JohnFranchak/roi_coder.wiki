The user interface is designed to allow a coder to rapidly move through the video and code ROIs using the left hand on the keyboard and the right hand on the mouse (and switching to the arrow/number keys for fine-tuning if necessary). Keyboard shortcuts are shown in the software and will be noted for each function in brackets. For example, prev [a] means the 'a' key on the keyboard will go back 1 frame.
## Navigating the video
The progress bar below the video shows frames that have been coded (in black) and shows the location of the current frame with a red line. A text box indicates the number of the current frame in the user interface. There are several options for navigating to different frames in the video. 
### Step through the video frame-by-frame
The prev [a] and [d] buttons move to the previous and next frames. This is useful when coding a particular section of a video, but would be too slow for moving quickly to different points in a video. 
### Using the slider to quickly jump through the video
Use the slider at the bottom of the video to quickly jump through the video. You can click on the left arrow or drag the bar like you would when scrolling a web page.
### Playing and rewinding the video
To play the video, press the spacebar. The video will play at an arbitrary speed to allow you to visualize how your ROIs change over time. Press the spacebar again to stop. Press [r] to rewind the video and again to stop rewinding. 
## Coding ROIs
A single ROI can be coded on each frame and saved to the output file. To code multiple ROIs for a video, simply recode the video in additional passes and save to different csv files. If an ROI has been coded, a black bar will be displayed in the progress bar. When that frame is loaded, the ROI will be displayed by a yellow rectangle. 
### Record and move an ROI
Use the record function [w] to draw an ROI on a frame. Once you hit record, the mouse will change to cross hairs. Click the upper-left corner and then the lower-right corner and the yellow ROI box will appear. Once the ROI box is displayed, you can click and drag to change its location. ROIs are always editable, simply return to a frame to re-record or change the location. Clicking record on an already-coded frame will overwrite with a newly coded ROI.
### Clear an ROI
If you would like to delete an ROI from a frame, simply select the clear function [s].
### Copy and ROI to the next frame
Locations for ROIs are often similar from one frame to the next. Use the copy function [e] to advance to the next frame while copying the ROI from the previous frame. Fine-tuning or dragging the ROI allows the user to make slight adjustments. 
### Fine-tuning ROIs with the keyboard
ROIs can be fine-tuned with a set of keyboard functions. Open the keyboard shortcuts directly from the software for a reminder.
#### Nudge ROIs using the arrow keys
Simply press the arrow keys to move the ROI precisely within the image. The default nudge size is one pixel. You can use [PgUp] and [PgDwn] to increase or decrease the nudge size as needed.
#### Make the ROI larger or smaller
The shrink [delete] and g [irownsert] functions will make the ROI smaller or larger while keeping it centered on the current location. Changing the step size with [PgUp/PgDwn] will change the rate of shrinking/growing.
#### Change the vertical/horizontal dimensions of and ROI. 
The number pad can be used to change the vertical/horizontal dimensions. [8] and [2] make ROIs taller or shorter and [4] and [6] make ROIs narrower and wider. Changing the step size with [PgUp/PgDwn] will change the rate of shrinking/growing.