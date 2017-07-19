For the program, it is really important to have your flood zones and dem grid line up. This is how you do it

Help: to open search you can either click the button or press "CTRL + F"


### 1: Creating a Mask ###
#### A: Open up the draw tool ####
In the menu bar, go to Customize--> Toolbars--> Draw.  This will open up the draw tool
#### B: Draw a rectangle ####
In the draw toolbar you just opened, click the option that looks like a rectangle, and draw a rectangle around the area you wish to make your mask. 

#### C: Make it a mask ####
Go to the Data Frame (often called layers if you havent changed it), and right click on it. Then go down to "Convert Graphic To Features"

Rename the output shapefile if desired and hit ok. 
If it asks you "Do you want to add the exported data to the map as a layer", click yes!

Delete the selected rectangle

NOW YOU HAVE A MASK TO USE!


### 2: Converting to Raster ###
If a file is not a raster, convert it to a raster!
Assuming your grid is either a polygon (floodzones) or a polyline (hat) then in search look for "<what ever object your file is> to Raster". This will convert it to a raster. It is REALLY IMPORTANT to do this before any clipping!

### 3: Clipping ###
Now it is time to clip the files!
Go to search again! Then search for "Extract by Mask". 

Input raster: <put path to the raster you want to clip here>
Input raster or feature mask data: <put the path to the mask you created in step 1 here>
Output raster: <the path & name you want to save the file to>

### 4: Convert to an ASCII ###
Back to search! Search for Raster To ASCII and click the option called Raster To ASCII.
Input raster: <put path to the raster you want to convert here>
Output raster: <the path & name you want to save the file to>


NOW YOU ARE DONE! If you converted multiple files that will be used together check your rows and columns to make sure they are the same. If they are different, please email calini@bowdoin.edu.

Any questions? Please email calini@bowdoin.edu