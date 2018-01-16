### Statistics

1233 lines of code with 43 functions defined (main file
1 additional file for global variables (17 lines, 1 function)

### Functions

**DispatchHeroDockWidget(QtGui.QDockWidget, FORM_CLASS) class**
**Communications **

    def request_help(self):

Request help to other stations (which are no full-working) to its dispatching process

    def autoOn(self):

Starts the Auto-dispatching process

    def autoOff(self):

Stops the Auto-dispatching process

    def cancelSelection(self):

Cancel the actual route

    def add_message_alert(self):

Add a message to the communication screen with one Brigade unit

    def select_route_1(self):

Select route 1 to the trucks indicated

    def select_route_2(self):

Select route 2 to the trucks indicated

    def select_route_3(self):

Select route 3 to the trucks indicated

    def add_truck_instance(self):

Add a new brigade unit to the trucks in station screen

    def delete_truck_instance(self):

Deletes a new brigade unit to the trucks in station screen

**Visual**

    def drawPolygon(self):

Function used to draw a polygon on the map canvas - interacts with CanvasReleaseEvent of the MapTool

    def zoomback(self):

Used to zoom back to the initial view after displaying the routes (and rezooming) when a car has been dispatched

    def buildNetwork(self):

Same function as in the MapTool class - used for AutoDispatch mode

    def calculateRoute(self):

Same function as in the MapTool class - used for AutoDispatch mode

**class MapTool(QgsMapTool)**

    def activate(self):

Sets the cursor when the MapTool class is activated and set as maptool

    def clear(self):

Cleans the canvas when closing the plugin

    def screenToLayerCoords(self, screenPos, layer):

Converts the coordinates from screen to layer when the map is clicked

    def canvasReleaseEvent(self, mouseEvent):

Activated when the canvas is clicked

    def buildNetwork(self):

Activated to build a (updated) graph network

    def calculateRoute(self):

Used to calculate the shortest path between the firestation and the destination

    def rezoom(self, zoomextent):

Used to change the extent of the canvas when a route is displayed

**globvars file** 

    def init():

Called when opening the programme to set up global variables

**DispatchHeroDockWidget(QtGui.QDockWidget, FORM_CLASS) class**

    def closeEvent(self, event):

Closes the plugin after cleaning the canvas and resetting the data layers

    def setSpeed(self):

Sets the speed when the simulation starts

    def importData(self, filename=''):

Imports the project file and sets up the layers. Project path is stored in cache.

    def importBridgesData(self, filename=''):

Imports the raw bridge opening data. It also parses the data and stores it in a variable. Path is stored in cache.

    def importVesselsData(self, filename=''):

Imports the raw vessel stream data. It also parses the data and stores it in a variable. Path is stored in cache.

    def resetLayers(self):

This is used to reset al layers to its original state

    def logVessels(self, vesselTime):

This function sets a bridges status to pending if a ship is approaching. It uses some conditionals to check if a ship will open the bridge. It also detects if the state of pending bridges has changed, to prevent the network to recalculate each time a ship arrives.

    def showBridges(self, bridgeTime):

This function updates the bridges and roads layer if a bridge opens. It also detects if the state of open bridges has changed.

    def startCounter(self):

Starts the simulation by running two threads.

    def cancelCounter(self):

Cancels the simulation and clears the screen, sets all states back to original

    def concludeCounter(self, result):

Cancels the simulation and clears the screen when the time is up.

** class TimedEvent(QtCore.QThread) **

This thread regulates the timing of bridges. each time it passes the open bridges of that moment, parsed from the bridge opening data. It has constant time interval, which can be regulated by the speed parameter.

** class TimedVesselEvent(QtCore.QThread) **

This thread regulates the timing of arriving vessels. It doesn't have a constant time interval, the time is passed from the parsed vessel stream data to simulate a realistic scenario. Each time is passes a vessel object to be checked if it will open a bridge. 

The two threads run separate but the speed parameter can regulate both of them.