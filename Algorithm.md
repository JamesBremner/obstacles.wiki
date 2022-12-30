The algorithm is a fast approximation of the travelling salesman problem which tries to minimize the amount of backtracking.

* Place nodes that must be visited on grid points, based on the obstacles and the view radius
* Set bestR to node count + 1
* Connect nearest nodes ( orthogonal and diagonal ) unless blocked by an obstacle
* Create a mathematical graph of nodes and connections
* Loop S over nodes
   * Construct a spanning tree for the graph starting at S
   * Connect leaf nodes of spanning tree
   * LOOP P over leaves of spanning tree
        * Mark P visited
        * set v = P
        * While nodes remain unvisited
            * Set w to connected unvisited node nearest to v
            * IF w does not exist 
                * Set w to nearest reachable node on spanning tree
                * Increment visits to nodes on path between v and W, excluding v and w
            * Mark w visited
            * Set v to w
        * Set R to number of nodes visited more than once
        * IF R < bestR
           * Set bestR = R
           * Set bestPath to current path
        * IF R == 0 output bestPath and STOP
* output bestPath and STOP

