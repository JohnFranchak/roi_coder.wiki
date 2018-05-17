## Format of ROI coding .csv files

Each roi coding .csv file has 6 columns:  
`X1 Y1 X2 Y2 CODED FRAME`  

`X1` = **X** location of the *bottom-left* corner of the ROI  
`Y1` = **Y** location of the *bottom-left* corner of the ROI  
`X2` = **X** location of the *upper-right* corner of the ROI  
`Y2` = **Y** location of the *upper-right* corner of the ROI  
`CODED` = 0 if no ROI was coded, 1 if an ROI was coded  
`FRAME` = video frame number  

The coordinate origin is the upper-left corner of the image [0,0], with X values increasing from left to right and Y values increasing from top to bottom. In a 640x480 image the lower right corner would be [640,480].
  


