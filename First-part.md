* Represents a positive directional weighted graph.

### Classes
**-DWGraph_DS:** represents a directional weighted graph.

**-DWGraph_Algo:** represents a Directed (positive) Weighted Graph Theory Algorithms

### Methods

* isConnected- 

* shortestPathDist- This method run over all the nodes connected between from src to dest (-->) and all their neighbors
                    and changing the tags of the nodes according to this calculation:

                    my tag = my neighbor's smallest tag+the edge between me and my neighbor.

                    The calculation using PriorityQueue to find the lowest weight neighbor.

                    returns the shortest path consider edge's weight