The algorithm is a fast approximation of the travelling salesman problem which tries to minimize the amount of backtracking.

* Place nodes that must be visited on grid points, based on the obstacles and the view radius
* Connect nearest nodes ( orthogonal and diagonal ) unless blocked by an obstacle
* Create a mathematical graph of nodes and connections
* Calculate a spanning tree for the graph
* Connect leaf nodes of spanning tree
* While nodes remain unvisited
   * Travel along spanning tree selecting nearest connected node until leaf reached
   * IF it exists, travel to nearest connected unvisited leaf node on spanning tree
   * ELSE to nearest reachable node on spanning tree