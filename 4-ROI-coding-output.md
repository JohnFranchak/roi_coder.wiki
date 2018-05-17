## Format of ROI coding .csv files

Each roi coding .csv file has 6 columns:  

`X1` = **X** location of the *bottom-left* corner of the ROI  
`Y1` = **Y** location of the *bottom-left* corner of the ROI  
`X2` = **X** location of the *upper-right* corner of the ROI  
`Y2` = **Y** location of the *upper-right* corner of the ROI  
`CODED` = 0 if no ROI was coded, 1 if an ROI was coded  
`FRAME` = video frame number  

The coordinate origin is the upper-left corner of the image [0,0], with X values increasing from left to right and Y values increasing from top to bottom. In a 640x480 image the lower right corner would be [640,480]. In the example below, the ROI was not present on frames 1-3, then was coded for frames 4-6. On frames 4-6, a rectangle 10 pixels wide and 15 pixels high moved 2 pixels to the right on each successive frame.

|X1  |Y1  |X2  |Y2  |Coded  |Frame  |  
|---|---|---|---|---|---|  
|0  |0  |0  |0  |0  |1  |    
|0  |0  |0  |0  |0  |2  |  
|0  |0  |0  |0  |0  |3  |  
|5  |20  |15  |5  |1  |4  |  
|7  |20  |22  |5  |1  |5  |
|9  |20  |25  |5  |1  |6  |    


  


