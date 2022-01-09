# Classes explanations:
### 1. Node:
id: integer that represents the node.<br>
weight: keeps the shortest path from a different node.<br>
x: x location of node.<br>
y: y location of node.<br>
edge_out: list of edges coming out from node.<br>
edge_in: list of edges coming into node.<br>
father: returns other node id, used for dijakstra.<br>
visited: bool, used for BFS.<br>
<br>
### 2. DiGraph:
mc: counts the differences that where made in the graph.<br>
nodes: dict of nodes holdint node id and node data.<br>
<br>
***functions:***<br>
* _v_size:_ returns the amount of nodes in the graph.<br>
* _e_size:_ returns the amount of edges in the graph.<br>
* _get_all_v:_ returns a dict of all nodes in graph.<br>
* _all_in_edges_of_node:_ returns a dict of all edges going out from a specific node.<br>
* _all_out_edges_of_node:_ returns a dict of all edges coming in from a specific node.<br>
* _get_mc:_ return the amount of differences that where made in the graph.<br>
* _add_edge:_ connects two nodes in the graph with an edge.<br>
* _add_node:_ adds a node to the graph.<br>
* _remove_node:_ removes a node in order of k when k are the edges connected to the node.<br>
* _remove_edge:_ removes a edge according to keys of nodes.<br>
* _return_dict:_ returns a string in dict version.<br>
<br>

### 3. GraphAlgo:
DiGraph: holds a graph.<br>
<br>
***functions:***<br>
* _init:_  initializing the graph.<br>
* _get_graph:_  return the graph of this object.<br> 
* _is_connected:_  return true if we can get from each node of the graph to any other node by the edges, otherwise return false.<br>
* _BFS:_  Runs on the graph in transition of BFS, in this way it goes through all the vertices in the graph that have access (connected with some edegs).<br>
* _get_transpose:_  the function returns a transpose of the graph.<br>
* _shortest_path:_  return the path and the weight of the shortest path between src and dest using dijkastra algorithm.<br>
* _dijkstra:_  An algorithm that runs on the entire graph, gets one node to be the source and initializes the weight of all of the other nodes to be the minimum path from the source node to the node itself.<br> 
pseudocode:<br>
![image](https://user-images.githubusercontent.com/80401712/145459603-e3d2347c-77b8-4f8e-b4f7-14f19838e18f.png)<br>
_relax:_  help function for dijkastra, Updates key and pointer for each node, and removes the irrelevant nodes from the list Q.<br>
pseudocode:<br>
![image](https://user-images.githubusercontent.com/80401712/145459660-12d71edd-f916-410c-a399-a7e877eb5463.png)<br>
* _center:_  return the node which represents the center of the graph by using dijkastra algorithm.<br>
* _center_of_node:_  help function for center, find the length of the longest path between the src node to the farthest (going in the shortest path that can be reached to each node).<br>
* _TSP:_  Gets list of nodes, return the nodes in the order that creates the shortest path that contains them all (the traveling agent problem).<br>
A greedy algorithm, starting from the first node in the list, goes over all the other nodes in the list and returns the node in the shortest path by using dijkastra algorithm (can also pass in nodes that are not in the list but in the graph), once a node enters the sorted list it's removed from the list we received. Each time pulling out the next node closest to the current node.<br>
* _save_to_json:_ save the graph to a new json file.<br>
* _load_from_json:_ creat the graph from json file. <br>
* _plot_graph:_ plots the graph using matplotlib.<br>


### In order to run our code:
Download the codes to your Python coding environment, include JSON files. <br>
Create a new GraphAlgo() object and upload the requested JSON file using the load_from_json function in GraphAlgo.<br>
Run the functions and view the results and the plotting.