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

Here is an actual use of contructing a NodeData object and using some of it methods:

```
    # Initializing a NodeData object filling all of it's fields - key, weight, location, info and tag.
    node1 = NodeData(key=1, weight=2.5, location=(1, 2, 3), info="Hello Wiki Readers!", tag=-1)
    # Initializing a NodeData object with a key, the default constructor must receive a key!
    node2 = NodeData(key=2)
    # Setting the node2 weight field to 1 
    node2.set_weight(1)
    # Setting the node2 location field to the tuple (7,7,7)
    node2.set_location((7, 7, 7))
    # Printing the object node2 - the str method returns a string representing the Node in a JSON format
    print(node2)

    output: 
{
    "_key": 2,
    "_weight": 1,
    "_location": [
        7,
        7,
        7
    ],
    "_info": "",
    "_tag": -1
}

```
You can think of each NodeData object as a complicated object such as:

![Node](https://user-images.githubusercontent.com/74153075/104137060-bd42a180-53a2-11eb-807a-d9ebbc1a0ec7.PNG)

In this example the info and tag fields of the node from the code pharagraph weren't initializes so it was set to default values.

Those are all the methods in this class, a very simple class with a few basic methods.