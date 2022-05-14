# Develop Background Traffic Elimination (BTE):
### 1. Edge data collection
This process is conducted in a simulation with only background traffic (i.e, no buses) because the collected data is fair between edges with buses and without buses. Therefore, we can simulate with the BTE model even for novel routes that we do not have in the real world.

For each interval (e.g., 1 minute), record current traffic-flow speed of all edges. The code can be found at [here](https://github.com/smarttransit-ai/transit-gym/blob/master/simulation/background_traffic_elimination/data_collection/log-edge-data-in-normal-simulation.ipynb)

### 2. Logic to mimic background traffic
Currently, set the speed limit of edges to the recorded speed of that step. Proposed #TODO: a calibration to find the optimal formula.
```
if ((step % INTERVAL == 0) & (step in self.edge_data)):
    for item in self.edge_data[step]:
        self.traci.edge.setMaxSpeed(item['edge_id'], item['edge_speed'])
```


# Evaluate:
### 1. Data collection
* Collect bus trajectories in the simulation with background traffic. The code can be found [here](https://github.com/smarttransit-ai/transit-gym/blob/master/simulation/background_traffic_elimination/data_collection/log-bus-data-in-normal-simultion.ipynb)

* Collection bus trajectories in the simulation using BTE

### 2. Visualization
Jupyter notebooks can be found [here](https://github.com/smarttransit-ai/transit-gym/tree/master/simulation/background_traffic_elimination/data_collection)

