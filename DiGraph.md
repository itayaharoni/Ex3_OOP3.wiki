This class implements a directed weighted graph and the set of methods applicable on it, this class uses the NodeData class to make the graph. The class has very simple methods such as: adding a vertex, removing a vertex, connecting two vertices, removing an edge and so on.

Here is an example of how to create a graph instance and use it's variety of methods:
```
        // Creating a new DiGraph instance - the graph is currently empty
        graph=DiGraph()
        // Adding a vertex with the key 1 to the graph
        graph.add_node(1)
        // Adding a vertex with the key 2 to the graph
        graph.add_node(2)
        // Adding a vertex with the key 3 to the graph with location (1,1,1)
        graph.add_node(3,(1,1,1))
        // Connecting the vertices with the src key 1 and the dest key 2, with the edge weight 3
        graph.add_edge(1,2,3)
        // Connecting the vertices with the src key 2 and the dest key 3, with the edge weight 1
        graph.add_edge(2,3,1)
        // Connecting the vertices with the src key 3 and the dest key 1, with the edge weight 2
        graph.add_edge(3,1,2)
        // Retrieving the graph nodes in a form of a dictionary, the key is their node id and the value is the NodeData with the according node id
        GraphNodes=graph.get_all_v
        // Retrieving the group of edges out of the node with the key 1 in a form of a dictionary, the key is the is the dest node id and the value is q 
        // the weight
        EdgeGroupNode1= graph.all_out_edges_of_node(1)
        // Retrieving the group of edges into the node with the key 1 in a form of a dictionary, the key is the is the dest node id and the value is q 
        // the weight
        node_data v=graph.all_in_edges_of_node(2)
        // Printing the graph
        print(graph)
        // Removing a node with the key 1 from the graph, removes all of the edges connected from and to it
        graph.remove_node(1)
        print(graph)
        // Printing the number of changes that was done on the graph
        print(graph.get_mc())
        // Printing the number of node in the graph
        print(graph.v_size())
        // Printing the number of edges in the graph
        Sprint(graph.edgeSize())

        output: Graph: |V| = 3, |E|=3
                Graph: |V| = 2, |E|=2
                7
                2
                1
```
When we first created the directed weighted object "graph" we it was:

![graph](https://user-images.githubusercontent.com/74153075/102719087-9689d180-42f4-11eb-890c-c209e45e33ac.jpeg)

and then we deleted the node with the key 1, which removed the node and all the edges to and from it:

![graph_removed_node](https://user-images.githubusercontent.com/74153075/102719094-9f7aa300-42f4-11eb-8fd0-968b994198e0.jpeg)

Most of the methods of this class are quite simple, this class can support an instance of a graph that contains up to 100,000 vertices.
There are some more complicated methods applicable on this graph, but they are implemented in the DiGraph class.