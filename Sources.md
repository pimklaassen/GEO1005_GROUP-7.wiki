To develop the widget, different sources has been implemented to obtain the required data:

### Road network

To define the Rotterdam road network has been used a Data Base provided by the supervisors with a set of nodes. This Data 
Base is based on the year 2016.

### Map layer

Map layer based on Web Map Tile Services, provided by the government on geodata.nationaalgeoregister.nl (also known as PDOK) by  OGC® Standards. The source provides a Netherlands ground layer map with infrastructures and buildings. 

### Fire-Brigade Trucks

The different types of trucks that are used by the Dutch fire brigades have been compiled from internet research (see scheme below). An example list of such trucks is loaded by default in the plugin. 

![](https://github.com/pimklaassen/GEO1005_GROUP-7/blob/master/Truck%20list.png)  

### Vessel data

Recording ships is possible with the AIS (automatic identification system) signals which are sent to avoid collisions on waters. To stream this data, an recording antenna infrastructure and data streaming servers are needed. Within this project, these ones were generously provided by a company called vesselstracker (https://www.vesseltracker.com/). Using a JSON stream transmitted by TCP protocol, they shared data for the port of Rotterdam with us.
To limit the amount of data recorded for the sample file, we filtered the stream on several criterion:
- position and heading of the ships (proximity to the opening part of the bridges)
- speed of the vessels (in order to exclude static ships)
- dimensions (width and length)
For instance, the filtered and recorded data in the sample file dates from the 02nd of January. For this project, the focus was on the Erasmus and the Koninginne bridges which are located on the main river, the new Maas. In fact, this is where the biggest ships which are less maneuverable pass - in opposition 

From a data perspective, the main challenge is that the ships do not send their height within the AIS message. Therefore, height data needs to be deducted from other factors such as height and length. During the project it was observed that from more than 80m of length on, bridges do generally open.
This data analysis aspect is an interesting issue which the team would like to deepen in upcoming projects. 

### Bridge locations

The Dutch government provides a dataset with all movable bridges at the following address:
https://data.overheid.nl/data/dataset/beweegbare-bruggen-in-nederland

### Bridge status

A stream of the real-stime status of the bridges is provided by the government too. This is an XML stream which is available at the following address: http://opendata.ndw.nu/ (select the brugopeningen.xml.gz file). In order to record the data, this one has been filtered on location of the bridges: only the bridges of Rotterdam have been recorded.

