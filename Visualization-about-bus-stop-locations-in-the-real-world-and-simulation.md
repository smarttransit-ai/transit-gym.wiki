Source location:
```
transit-gym
└───delay_debugging
    └───bus_stop
        │ jupyter notebooks
```

/delay_debugging/bus_stop

# Data collection and preprocessing

## Real world

Data comes from the shape file by Carta.
```
SHP_6483edd4_2022-05-09-11-48-38.zip
│   stops.shp
│   stops.dbf    
│   stop.prj
│   stop.shx
└───
```

Use *geopandas* to read the shape file. After that, we got a dataframe as:
| map_id  | map_name  | stop_id  | stop_name  | lines  | geometry |
|---|---|---|---|---|---|
| 6483edd4 | APRIL 2022 | 1303 | 10TH + BALDWIN | 13 Rossville (Inbound) | POINT (-85.30076 35.04167) | 
| ... |

To convert from POINT to latitude and longitude:
```
df['lat'] = df.geometry.x
df['lon'] = df.geometry.y
```

## Simulation

Get all bus stop ids:
> traci.simulation.getBusStopIDList()

For each bus_stop_id:
1. Get start position (in meter), i.e, how far from the bus stop to the start point of the lane
> pos = traci.busstop.getStartPos(bus_stop_id)
2. Get lane_id
> lane_id = traci.busstop.getLaneID(bus_stop_id)
3. Get edge_id
> edge_id = traci.lane.getEdgeID(lane_id)
4. Get coordinate (enable toGeo=True to get real-world coordinate, else this function returns the position in (x, y) of SUMO)
>  coor = traci.simulation.convert2D(edge_id, pos, laneIndex=0, toGeo=True)

# Visualization
By plotly.express

Output:
Overlapping of two red and blue points express a perfectly correct position
![Example output](https://github.com/smarttransit-ai/transit-gym/blob/master/delay_debugging/bus_stop/bus-stop-visualization.png)

