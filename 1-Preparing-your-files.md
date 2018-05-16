## Preparing your files

The software reads a single directory of sequential .jpg files using one of the following naming schemes:  
`1.jpg` OR `***_1.jpg`    
`2.jpg` OR `***_2.jpg`    
`3.jpg` OR `***_3.jpg`  
If you have a video file that needs to be converted to frames, use the included `extract_frames.m` tool to create a compatible frame directory. The software has only been tested for SD resolution frames (640x480 or 720x480). Higher-resolution images may not work correctly.

It is helpful to name each directory after the participant/stimulus/condition to avoid later confusion. Coding files will be saved directly into the video frame directory.

## Using the extract frame tool
Run `extract_frames.m` in the Matlab console. The user interface will ask you to select a Quicktime-compatible video file. The frames will be extracted and saved to a directory called 'frame_export'. Please note that this process can take several minutes to several hours depending on the length of the video. If you have long periods of video that do not need to be coded (and do not need to be synchronized with other sources), editing them out of the video first will make extracting and coding the frames more efficient. 

