### Step 1: Download and Unzip GTFS file to access the stops information:
Download the GTFS file from [20220111.zip](https://github.com/smarttransit-ai/transit-gym/tree/master/manual_files/data), unzip, and  and put into folder Create_bus_stop_additional_xml.  

`$ sudo apt install unzip`

`$ unzip 20220111.zip`

### Step 2: Preparing the folder 
Download [Chattanooga_SUMO_Network.net.zip](https://github.com/smarttransit-ai/transit-gym/tree/master/manual_files/SUMO_simulation)  and put into folder Create_bus_stop_additional_xml .


### Step 3: Find bus stops' positions on the network and  Create bus stop additional XML:

Using TraCI to interact with SUMO and using ([BusStopXMLGenerator.ipynb](https://github.com/smarttransit-ai/transit-gym/blob/master/manual_files/codes/BusStopXMLGenerator.ipynb)).

### Step 4: 
Put the output file (busStopsCARTA.add.xml) into the folder to run the simulation. 

