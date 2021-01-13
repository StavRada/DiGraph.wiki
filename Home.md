Welcome to the DiGraph wiki!

This project is the fourth and final project to create a weighted graph.
In the other three projects we wrote in JAVA and even created a Pokemon game by using the graph.
this project we write in the Python programming language.

# Structure
## node:
In this class we have implemented operations at a node (vertex) in a weighted graph (directional). key, location(position), weight, tag and info of each node.
## edge:
In this class there are edge thst consists of 2 nodes - src and dest and each edge has a weight.
## DiGraph:
In this class there is edges size, mode counter (mc) and graph, I used hash map for the nodes and hash map for the edges. the functions in this class are:
* v_size- returns the vertex(nodes) size in the graph.
* e_size- returns the edges size in the graph.
* add edge- Adds an edge to the graph.
* add_node- Adds an node to the graph.
* remove_node- Removes a node from the graph.
* remove_edge- Removes a edge from the graph.
* get_all_v- returns a dictionary of all the nodes in the Graph, each node is represented using a pair (node_id, node_data).
* all_in_edges_of_node- returns a dictionary of all nodes connected to (to) node_id.
* all_out_edges_of_node- returns a dictionary of all nodes connected from node_id.