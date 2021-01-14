Welcome to the EX3-OOP wiki!
This project is about implementing a Dirceted Weighted Graph (as defined at Graph Theory - link to wikipedia below) with bunch of Algorithms in Python, and comparing it 
to the NetworkX Python Library, which is a library for creating graphes, and comparing it to my Java implementation (link to the repository below)


***
In this Project I implemented 2 abstract classes (given by my OOP Course lecturer) with two classes, and a class the represents a node in the graph: 

### 1.NodeInfo ### 
This class represents a node in a graph, and stores the weight,key, all the edges that go out from the node and go into the node.
The class includes the following methods:

1.get_key - getting an integer represents the id of the node
2.get_weight  -getting a float represents the weight of the node
3.set_weight - setting a float as the node's weight 

### 2.DiGraph ### 
This class represents the directed weighted graph. 

The class includes the following methods:

1. v_size() - return a number of vertices (nodes) in the graph 

2. e_size() - return the number of edges in the graph

3. get_all_v() - return a dictionary with all the vertices in the graph (every node object mapped by its id)

4. get_mc() - return and integer represents the mode count (number of changes) of the graph

5. all_out_edges_of_node(node_id : int) - return a dictionary with all the edges that going out from the node (the weight of the edge is mapped by the destination node's id)

4. all_int_edges_of_node(node_id : int) - return a dictionary with all the edges that going into the node (the weight of the edge is mapped by the source node's id)

5. add_node(node_id : int) - add a node with a given id to the graph (return true if the node was successfully added)

6. add_edge(self, id1: int, id2: int, weight: float) - add an edge to the graph between node1 (represented with id1) as the source and node2 (represented with id2) with weight given (return true if edge was successfully added)

7. remove_node(id1 : int) - remove a node given from the graph(and all the edges connected to it, return true if the node was successfully removed)

8. remove_edge( node_id1: int, node_id2: int) - remove edge between node1 and node2 from the graph (return true if the edge was successfully removed) 

### 3.GraphAlgo ### 
This Class provides a bunch of algorithms the apply on a directed weighed graph. 
The class has the following methods:

1. save_to_json( file_name: str) - save the graph which the Algo object is initialized on in a json format to a file named and placed by a String given (the method will return true if the graph was successfully saved)

2. load_from_json( file_name: str) - load a graph from a json formatted file(the method will return true if the graph was successfully loaded)
   For example to a json formatted graph - see below.

3. shortest_path(self, id1: int, id2: int) : returns a tuple with the shortest path length and an array with the ids of the nodes in the pat between two nodes in the graph. This implementation uses Dijkstra's algorithm (wikipedia link below)

4. connected_component( id1: int) : returns a list with ids of the nodes in the strongly connected component which the given node is at. This 
implementation uses a version of Kosaraju's Algorithm with a BFS (wikipedia link below)

5. connected_components() : returns a list of lists, each list contains ids of a single strongly connected component, such that all the lists in the list represents all the strongly connected components in the graph.

6. plot_graph(): plotting the graph using matplotlib library. 

### ### 

## Comparisons: ## 

In this project, I compared this implementation with my Java Implementation and NetworkX library for graphes as mentioned. 
To see the Comparisons - see Comparisons Page. 

## ## 
### Related Links and Notes: ### 
 
