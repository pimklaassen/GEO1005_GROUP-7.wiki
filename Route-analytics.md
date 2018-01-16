The actual version of the widget bases the calculation of the optimum route on two different variables:

---Road network---
***
Just as in the sample project file, dispatchers can load a vector layer of type linestring in order to build a graph for the shortest path calculations. Additionally, a set of source points which contains all the intersections of the line network has to be created (using the built-in intersect tool of qgis) so that the network does not need to be re-built for each new destination: instead, the closest intersection is selected for each chosen destination. 

In manual dispatching, two alternative routes are computed additionally to the first one. To compute them, two via points are computed on a line which is perpendicular to the straight and direct line between the origin and the destination, cutting it in the middle. These two points are located on each side and their set-off depends on the length of the straight direct line:
- for a direct distance of less than 1000m, the set-off is 2 times the direct length
- for a direct distance of more than 1000m but less than 3000m, the set-off is the direct length 
- for a direct distance of more than 3000m but less than 6000m, the set-off is 0.5 times the direct length 
- for a direct distance of more than 6000m, the set-off is 0.25 times the direct length

Using these two points, the closest crossings (which has been marked as such in the source-points - either manually or automatically) is then identified for each of them. These two crossings are then used as via points and the alternative routes are calculated forcing them to pass through these ones. 

---Bridges---
***
To ease the process of the dispatchers, the route takes into consideration the status of the different bridges that might be open. This is done in several steps:
1) The bridge status data (both predictions of openings basing on AIS data and actual openings of the bridges) is loaded by a thread. 
2) For each bridge opening (real or predicted) or closing (only real), an attribute is changed in the attributes of the road network layer. This change is performed on two layers: the bridges layer which is used to display the bridges in red or yellow (depending on their status) and the roads layer which serves in the next step (and has no conditional formatting)
Also, each time a change is detected, a variable to re-build the network before the next route calculation is triggered. 
3) The graph for the shortest path calculation is built basing on a copy of the roads network in which only the active parts are used.
