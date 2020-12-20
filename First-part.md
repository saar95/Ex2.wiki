* Represents a positive directional weighted graph.

### Classes
**-DWGraph_DS:** represents a directional weighted graph.

**-DWGraph_Algo:** represents a Directed (positive) Weighted Graph Theory Algorithms

### Methods

* isConnected- This method starts at the first node in the graph, changes his tag to 0 than move all over his neighbors
     * and changes their tags to 0 and so on till the last node in the graph.
     * Checking all the nodes tag in the graph If one of them !=0 return false.
     * Then the method resets all the nodes tag and turns all the edges in the graph using redirect function.
     * and run again from the same node, changing all his neighbors tag to 0 and so on.
     * The method Checks all the nodes tag in the graph If one of them !=0 return false else return true.

* shortestPathDist- This method run over all the nodes connected between from src to dest (-->) and all their neighbors
                    and changing the tags of the nodes according to this calculation:

                    my tag = my neighbor's smallest tag+the edge between me and my neighbor.

                    The calculation using PriorityQueue to find the lowest weight neighbor.

                    returns the shortest path consider edge's weight