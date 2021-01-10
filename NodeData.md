NodeData - This class is an implementation of a vertex in a directed weighted graph, each node consists of 5 fields:
- Key - an int which is unique to each node in the graph, helps identify the vertex.
- Weight - a float, represents the weight of the node, each node has a weight since this graph is a weighted graph.
- Location - a 3-float-tuple, represents a 3D Point in space which is the location of the node, each (x,y,z) coordinates.
- Info - a str, represents the meta data of the node.
- Tag - an int field used in the more complicated algorithms to calculate.
This class has simple getter and setter for each field, other then the simple getters and setters this class has some other simple methods
such as: 
- equal - receives two nodes, returns true iff (if and only if) all of the node's fields are identical. 
- str - prints the node in a JSON format.
- repr - prints the node in a JSON format.
- lt - receives two nodes, return 1 if this node's weight field is bigger then the other, -1 if smaller and 0 if equal.

And that's pretty much it about this simple class.
