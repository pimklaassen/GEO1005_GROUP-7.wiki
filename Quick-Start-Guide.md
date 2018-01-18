## Installation

To install the plugin, unzip the downloaded folder and deploy it using pb_tool.

Important note: as the plugin needs to write files (both temporary and records) it only works when run in qgis as administrator! Also, it does not run on mac as even with administrator rights file access is denied (as there was no Mac available when developing this issue could not be discovered before releasing).

## Data loading tab

![](https://github.com/pimklaassen/GEO1005_GROUP-7/blob/master/Designer%20tab.png)

*Loading data
When opening the plugin, the first tab that pops up is the data loading tab. Starting a simulation can be done in 5 easy steps:
1) Among all buttons, the only clickable one should be the 'select project data'. In the zip file, go into the 'sample_data' folder and select the project file. 
2) The second button should now be enabled - load the bridges data. The explorer should normally open in the same 'sample_data' folder where a file named 'bridges data' needs to be selected.
3) Now the third button becomes active: the 'vessel data' file should be selected here. 
4) When all files are loaded, the start simulation button at the bottom should be selected. If the user wishes so, he can set the speed of the simulation which is set to 5 by default. The interface automatically jumps to the dispatcher tab which is described below.
5) You can check whether the simulation runs correctly by checking whether messages appear in the 'opening bridges' and 'approaching vessels'. 

*Exporting the dispatching log to the location of your choice
1) When the button 'stop simulation' is clicked or the simulation stops by itself because of the files having reached their end - a message pops up and asks the user to select a location to export a logfile of the dispatches
2) Select the folder of your choice to store this log and click 'ok'. The name of the folder cannot be specified so leave the text box at the bottom empty. If you do not wish to export the data, click on 'cancel'.

## Dispatcher tab

![](https://github.com/pimklaassen/GEO1005_GROUP-7/blob/master/Dispatcher%20tab.png)

When this tab opens, one will see the location of the fire-station 'Baarn' in orange on the map.

The plug-in is built in a way to display instruction messages on the top of the screen - the user might read the part 'standard functions' or follow these messages and jump to the section 'extra functions' lower. 

---standard functions---

* Drawing a polygon to display the calamity location
1) Click on the 'draw calamity zone' button which should then show light blue.
2) Click on the map at each corner of the calamity zone. First a line, then a polygon should appear. 
3) Click on the 'draw calamity zone' button again. This one should stop being light blue. 
Note: This operation can be repeated to redraw the calamity polygon. 

* Standard dispatching
1) Pick the dispatching destination by clicking it on the map canvas. Three routes (green, blue and orange) should display.
2) Pick a truck in the list 'trucks in station'.
3) Click on one of the three colored 'Route' buttons to dispatch the truck on the route with the corresponding color. 
Note: to dispatch another truck, the destination must be clicked on the map canvas again. To dispatch several trucks using the same route, use automatic dispatching. 

*Automatic dispatching
Note: to activate/deactivate the auto-dispatching mode, click the button “AutoDispatch On” or “AutoDispatch off”, correspondingly.
1) First pick the dispatching destination by clicking on the canvas. The destination stays the same as long as the canvas is not clicked another time. 
2) Then, in the list of trucks in station, double click the truck that should be dispatched. This one is then automatically dispatched using the shortest available route (considering open bridges in real time). 

---Extra functions---

*Reassigning a route
It is possible to reassign a route to a truck which is already en route, by 
1) selecting the truck in the “Truck in route screen”, 
2) checking the “Reassign” box and and clicking on the new route (works only in standard dispatching mode, the destination needs to be clicked on the canvas in that case too). 
Note: To stop reassigning routes, simply uncheck the button by clicking on it again.

*Sending a dispatched truck back to the station
1) Select the truck in the 'trucks in route' list 
2) and then click the button 'Send truck back to Station'. 

*Sending a message to a truck
1)Select a truck in the 'trucks in route' list.
2)Type a message in the text bar at the right to the 'add' button
3)Click on add - the message will then appear in the message window on the bottom.


 
