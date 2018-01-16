## Data loading tab

![](https://github.com/pimklaassen/GEO1005_GROUP-7/blob/master/Designer%20tab.png)

When opening the plugin, the first tab that pops up is the data loading tab. Starting a simulation can be done in 5 easy steps:
1) Among all buttons, the only clickable one should be the 'select project data'. In the zip file, go into the 'sample_data' folder and select the project file. 
2) The second button should now be enabled - load the bridges data. The explorer should normally open in the same 'sample_data' folder where a file named 'bridges data' needs to be selected.
3) Now the third button becomes active: the 'vessel data' file should be selected here. 
4) When all files are loaded, the start simulation button at the bottom should be selected. If the user wishes so, he can set the speed of the simulation which is set to 5 by default. The interface automatically jumps to the dispatcher tab which is described below.
5) You can check whether the simulation runs correctly by checking whether messages appear in the 'opening bridges' and 'approaching vessels'. 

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
It is possible to reassign a route to a truck which is already en route, by selecting the truck in the “Truck in route screen”, checking the “Reassign” box and and clicking on the new route (works only in standard dispatching mode, the destination needs to be clicked on the canvas in that case too). To stop reassigning routes, simply uncheck the button by clicking on it again.

*



--- 

The Dispatcher tab contains the interaction between dispatchers and Brigade units. The first step is to select a route for 
the brigade unit. This can be done selecting a truck of the “Trucks in station” screen and clicking in one route.

It is possible to add or delete trucks which are able in the station using the “Add Truck” or “Delete Truck” buttons (the 
name of the truck must be mentioned using the correct key message)

Key message: id_truck name_car use_car type

Example: 0001_CARP 320T_C_H

It is possible to reassign a route, selecting a truck in the “Truck in route screen” and clicking in the new route (the 
“Reassign” check box must be selected). 

To send a message to a brigade unit, you should select one truck from the “Trucks in route” screen and write the message. 
After that, click the “Add” button.

To Cancel a route, select a truck from the “Trucks in route” screen and click the “Stop” button.

--- Auto dispatching mode ---
To Activate/Disactivate the Auto-Dispatching mode, click the button “Auto On” or “Auto off”, correspondingly.

--- request help -- 
To request help in the dispatching process, select one station (It must not be full) and click the “Help” Button.
 
