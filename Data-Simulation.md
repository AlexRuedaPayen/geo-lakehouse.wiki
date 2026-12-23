# Data Simulation

The data we are going to work with is not real data. 

## Geography

file : ./src/simulaion/geography.py

The goal is to create a structure for different Geographical areas
- a unique idenifyier name (example : here Belval (University of Luxembourg) is "Z004")
- a city name (as known by humans, useful for check)
- a central point longitude and latitude (here coordinates are E and W in EPSG:84)
- the zone_type (either employmen, residential, mixed etc. => this is gonna be useful for our classifications on the likely purpose of one's traject)

Ths strcture is called "MobilityZone"

Overall we aim to create a list of MobilityZone object and to have methods to :
- read the lsit as a dataframe whose columns are attributes (if further developments => need to put a test to check that everything in the list is a MobilityZone obect)
- compute the distance between two MobilityZone objects
- create a translation operator (in meters east and north) of our MobilityZone object's coordinate


### The distance problem
Then we are going to compute the Haversine distance : this is the shortest distance between two points on earth using EPSG:84.. (in french we say "à vol d'oiseau")

Later GIS integration will actually be able to make more accurate distances, by integrating on PostGIS stored points.
Here's an innovation we can do : finding a way to compute the distance for overall trajects the fastest.

