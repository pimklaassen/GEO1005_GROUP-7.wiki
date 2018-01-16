![](https://github.com/pimklaassen/GEO1005_GROUP-7/blob/master/picture%20erasmus%20open.GIF)
Photo source: http://footo.nl/userphotos/2010/1004/6050oo76042098132.jpg

---Introduction---

Within the course GEO1005 Spatial Decision Support for Planning and Crisis Management of the Master of Science Geomatics at Delft University of Technology, students are required to design and develop a Spatial Decision Support System. The project takes place within a period of 10 weeks (mid-November 2017 until end of January 2018) and is supervised by the Professors S. Zlatanova and J. Gil. Practitioner’s input is provided by two firemen and R&D responsible (Mr. Debeer and Fransen) within the Safety Region Rotterdam-Rijnmond.

![](https://github.com/pimklaassen/GEO1005_GROUP-7/blob/master/Logo%20for%20wiki.GIF)

DispatchHero logo (own work)

---About the plugin---

Dispatch Hero® is a widget developed for Spatial Decision customers who are in charge of dispatching fire rescue
services to combat calamities that behove to fire brigade. With the functionalities that Dispatch Hero® provides to the 
performer of the dispatching process, not only quickness, but also the efficiency of the process will be improved.
	
Dispatch Hero® uses QGIS Trademark® software to represent useful data to dispatchers. Cartographic data has been used to 
create a widget to help Rotterdam fire department dispatchers in their task.

To develop an efficient interface, Qt Designer® has been used. The interface is a simple a clear representation of the 
outputs of the widget that allows any briefed user to efficiently dispatch firetrucks, taking into account open expecting-to-open bridges. The interface does not only allows the dispatchers to decide which is the best route to follow, but also to contact the brigade units and send them routes and other indications.

Dispatch Hero® is a Python language based program, developed using PyCharm® software, which has been created using 
different QGIS modules designated to spatial decision systems.

The main functions in a nutshell:
* Log area where a calamity has appeared 
* Import data for simulation: maps, bridge-openings, vessel positions
* Calculated optimal routes considering open bridges
* Send routes to the Fire Brigade Units 
* Communication with Fire Brigade Units
* Auto-dispatching mode for busy moments: less choice but faster workflow
