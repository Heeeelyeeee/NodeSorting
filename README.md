# NodeSorting

Compares two shortest-path algorithms, Dijkstra and ALT (A*, landmarks and triangle inequality), on a road network of the Nordic countries. Written in Java without graph libraries. University assignment, NTNU.

![Shortest path drawn on a map](VizualOfShortestPath.png)

## What it does

Given a start node and a goal node, the program:

- finds the fastest route with both algorithms
- prints how many nodes each algorithm visited, its average run time and the travel time of the route
- writes the route as coordinates to CSV, so it can be drawn on a map
- finds the nearest places of a given type, such as gas stations, from the start node

ALT uses precomputed distances to and from a landmark to steer the search toward the goal, so it can visit fewer nodes than Dijkstra. This version uses one landmark, Mehamn in northern Norway.

## Code

| File | Contents |
|---|---|
| `src/FindTarget.java` | Dijkstra, ALT and nearest-by-type search |
| `src/Filehandling.java` | Graph loading, landmark preprocessing, CSV output |
| `src/Main.java` | Input and timing |

## Run it

The map files are not in this repository. The program expects these in the working directory: `NordicKanter.txt` (edges), `NordicNodeToCords.txt` (coordinates), `NordicNodeToName.txt` (place names and types), and the landmark files `NordicAlt.txt` and `NordicAltReverse.txt`, which `makeAltReversedGraph()` was used to generate.

```sh
javac -d out src/*.java
java -cp out Main
```
