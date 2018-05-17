## Opening the software
Download the ROI Coder and move the entire directory to a location on your computer. Be sure to keep all of the included files together do not move files in and out of the 'util' directory. Open Matlab and navigate to the ROI COder directory. Type `roi_coder` in the command console and hit enter to start up the software. The user interface will open and you will see the basic instructions until you load data. If you want to see the keyboard shortcuts again, click on the "shortcuts" button. "Help" will open this user guide.

## Loading a directory of frames
Click on the 'Load folder' button and use it to select a directory of frames (as specified in the [prior section](https://github.com/JohnFranchak/roi_coding/wiki/1-Preparing-your-files)). Once you selected the directory, the software will check that the frames are ordered sequentially--this can take a long time depending on the size of the directory. Once loaded, the first frame will show in the display window.

## Loading previous coding
If you have previously saved coded for this directory of frames and the .csv file is *in the frame directory*, you will be prompted to load a coding file. Click yes and select the file you would like to load. Currently, this is the only way to load a coding file, so be sure your files are in the frame directory when you load the folder. If not, you must quit the program and restart it to load files because there is no separate load function. The software will verify that the number of frames matches the number of rows in the coding file. *Do not change the frame directory in any way after you begin coding--adding or deleting frames will result in the coding file no longer matching up with the frames.*

If you loaded a coding csv file, the save file name will be displayed in the interface. The coding progress bar at the bottom of the display shows which frames have been coded already. You can use the slider to navigate to the last coded location to resume coding. 

## Saving data
If you have loaded a csv file, clicking on the 'save data' button will save any changes you make to that csv file. An asterisk next to the file name indicates that there are unsaved changes, and will disappear if you click 'save data'. Clicking on the 'auto save' check box will automatically save your data every time you use the record, copy, and clear functions. However, even with auto save checked, dragging or fine-tuning your ROI will not be saved automatically until the next time you click record, copy, or clear (for performance reasons).

If you haven't loaded a .csv file, clicking on 'save data' will prompt you to create a new save file to your frame directory. I recommend naming your coding file roitype_subject#.csv so that you can easily aggregate your coding files for later analysis. If you select a file name that is already in use, you may overwrite data that have already been coded when creating a new save file so be careful. 

## Exiting the software
There is no exit button. Simply close the user interface figure to stop the program. Any unsaved changes will be lost. You can restart the software by typing `ROICoder` again in the command window without restarting Matlab. 
