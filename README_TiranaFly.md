# TiranaFly — Drone Delivery Logistics Optimization for Tirana

A course project exploring the design of a simulated drone-delivery network for Tirana using clustering, graph algorithms, constrained route planning, and battery-aware fleet scheduling.

## Project overview

The project models a drone delivery system using:
- **500 synthetic customer locations**
- **4 geographical delivery zones**, created with K-Means
- **4 local depots**, with depot positions adjusted to improve coverage
- A terrestrial road network obtained from **OpenStreetMap** through **OSMnx**
- Direct Euclidean distances for the simplified aerial-delivery model

The final depot configuration achieves **99.8% geographical coverage** (499 of 500 customers). One customer in Zone 2 remains outside the maximum round-trip flight range and is assigned an alternative nearby pickup point.

## Key results

| Metric | Result |
|---|---:|
| Synthetic customers | 500 |
| Delivery zones | 4 |
| Local depots | 4 |
| Customers covered by drone depots | 499 / 500 |
| Geographical coverage | 99.8% |
| Planned flight missions | 343 |
| Estimated drone fleet | 6 drones |
| Operating period | 8 hours (480 minutes) |
| Longest drone operating time | 447.47 minutes |
| Lowest final battery level | 20.41% |

### Customer distribution

| Zone | Customers | Coverage |
|---|---:|---:|
| Zone 1 | 326 | 326 / 326 (100%) |
| Zone 2 | 60 | 59 / 60 (98.33%) |
| Zone 3 | 64 | 64 / 64 (100%) |
| Zone 4 | 50 | 50 / 50 (100%) |

### Drone fleet allocation

| Drone | Missions | Flight time (min) | Recharge time (min) | Total time (min) | Final battery |
|---|---:|---:|---:|---:|---:|
| Drone 1 | 22 | 351.12 | 93.22 | 444.34 | 21.29% |
| Drone 2 | 32 | 345.61 | 91.21 | 436.82 | 21.61% |
| Drone 3 | 43 | 346.46 | 90.83 | 437.30 | 20.41% |
| Drone 4 | 56 | 352.66 | 94.52 | 447.47 | 22.22% |
| Drone 5 | 74 | 351.68 | 94.22 | 445.90 | 22.58% |
| Drone 6 | 116 | 287.01 | 95.52 | 382.54 | 67.87% |

The fleet size is an **estimate produced by the implemented scheduling heuristic**, not a proof of the globally minimum fleet size.

## Methods and algorithms

1. **K-Means clustering** — partitions the synthetic customer locations into four delivery zones.
2. **Depot placement adjustment** — refines local depot positions to improve round-trip aerial coverage while retaining four depots.
3. **Dijkstra's algorithm** — analyzes shortest paths in the terrestrial road network, including the central-depot-to-local-depot connections.
4. **Euclidean distance calculations** — approximate direct aerial distances between depots and customers.
5. **Nearest Neighbor heuristic** — constructs multi-customer delivery missions while respecting route-distance and payload constraints.
6. **Battery-aware fleet scheduling** — allocates 343 missions across the estimated fleet while tracking flight time, proportional recharging, battery reserve, and the 8-hour operating limit.

## Model assumptions

| Parameter | Assumption |
|---|---:|
| Maximum round-trip flight range | 15 km |
| Average drone speed | 40 km/h |
| Battery consumption rate | 1% per km |
| Maximum payload | 2.5 kg |
| Operating period | 480 minutes |
| Full recharge time | 60 minutes |
| Minimum battery reserve | 20% |

The 60-minute full-recharge time, proportional recharge calculation, and 20% reserve are project assumptions. Battery use is modeled as linear in distance.

## Repository structure

```text
TiranaFly/
├── Course Project.pdf
├── README.md
├── Optimizing drone delivery.docx
├── optimizing_drone_delivery.ipynb
├── Overview map.png
├── Delivery Visualization.png
└── 
```

The notebook contains the implementation, calculations, and visualizations. The report summarizes the problem formulation, methodology, assumptions, results, limitations, and recommendations.

## Limitations

- Customer locations and package weights are synthetic, not real customer or order data.
- Aerial routes use direct Euclidean distances and do not model buildings, no-fly zones, weather, or detailed flight corridors.
- Battery consumption is simplified and does not fully account for take-off, landing, wind, or payload-dependent energy use.
- Loading, unloading, maintenance, and turnaround times are not included in fleet scheduling.
- The one customer outside the final drone range is assigned an alternative pickup point.
- Nearest Neighbor and the fleet scheduler are heuristics; neither guarantees a globally optimal solution.

## Technologies

Python, Jupyter Notebook, NetworkX, OSMnx, scikit-learn, NumPy, pandas, SciPy, Matplotlib, OpenStreetMap.

## How to run

1. Clone or download this repository.
2. Install the required Python packages:
   ```bash
   pip install numpy pandas matplotlib networkx osmnx scikit-learn scipy jupyter
   ```
3. Open `optimizing_drone_delivery.ipynb` in Jupyter Notebook or VS Code.
4. Run the notebook from top to bottom.

The notebook downloads the road network from OpenStreetMap, so an internet connection is required for the initial data retrieval.

## Academic context

Course project for **Discrete Structures & Algorithms**, Project #1, Semester 2 (2026), under Prof. Dr. Fatos Xhafa.

## Team

Add the names of all three group members and, if desired, a brief description of each member's contribution.
