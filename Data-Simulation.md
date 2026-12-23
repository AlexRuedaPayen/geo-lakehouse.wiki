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


## Population

file : /src/simulation/population.py

output : data/synthetic/population.parquet

action : running generate_population()

We choose : 
- the size of the sample
- an employement probability (here it is indiscriminate whatever zone we are working on, but in later version we'll need to refine with Luxembourgish's INSEE data) 
- mobility profile probability : we have 20% to have somebody who doesn't move a lot, 60% quite medium, 20% quite a lot... in a later version we can again from INSEE data be a tinsy more precise

We then construct the sample.
We select a random home zone amongst all residential zones (which are MobilityZones listed either 'residential' or 'mixed'
We choose whether this person is employed or not, and their employement zone (same process as for their residential zones)
We choose a mobility profile for that person (idenpendtly from work)

Finally we get a row consisting of one's record:
- devidce_id (this is a user identifyier actually but we identify them through their smartphone here) 👀 
- home_zone_id
- work-zone-id (if relevant)
- is_emplyed
- departure_hour : we choose a random integer between 6 and 10 (so only day shift in our model)
- work_duraruon_hours : we choose a random integer betwween 7 and 9 (so no part-time in our model)
- mobility_profile


Limit : when scaling up, we need to do some stats to make sure the population of the area is fairly represented...

## Trajectories

file : ./src/simulation/trajectories.py

The goal is to generate trips within a period from <start_date> to <start_date> and <days> days later.


Dependency: the list of MobilityZone objects, limited to the ones listed on geography.py as get_zones().set_index("zone_id") -later on must be redefined as a constant-



