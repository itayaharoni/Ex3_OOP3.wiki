This class implements a set of more complicated methods on a directed weighted graph, those methods are:
1) short_path - Receives a source key and a destination key of two vertices in the graph, and returns a 2-item tuple, first item is the shortest distance between the two nodes, the second item is a list of the nodes of the shortest path between them in the same order: src -> node1 -> node2 -> .... -> dest. 
2) save & load - saves the graph of the class in a JSON format in the location received by the method and respectively loads a graph in a json
format from the received location.
3) connect_component - this method receives a node-id and returns a list of the node keys of the SCC associated with the node-id.
4) connect_components - this method returns a list of all the SCC in this graph, in a form of a list of lists, each SCC is a list.
5) plot_graph - draws the graph in using the matplot library.

We will explain the logic behind each method and how to use it.

Creating and initializing the graph of the class - this class uses the DiGraph class as the graph on which it apply it's method on,
for example let's create a simple graph:
```
        // Initializing a DiGraph object
        graph=DiGraph()
        // Adding a vertex with the key 1 to the graph
        graph.add_node(1)
        // Adding a vertex with the key 2 to the graph
        graph.add_node(2)
        // Adding a vertex with the key 3 to the graph
        graph.add_node(3)
        // Connecting the vertices with the src key 1 and the dest key 2, with the edge weight 3
        graph.add_edge(1,2,3)
        // Connecting the vertices with the src key 2 and the dest key 3, with the edge weight 1
        graph.add_edge(2,3,1)
        // Connecting the vertices with the src key 3 and the dest key 1, with the edge weight 2
        graph.add_edge(3,1,2)
```
The graph looks like this:

![graph](https://user-images.githubusercontent.com/74153075/102719424-c3d77f00-42f6-11eb-92ae-1a5b42da689a.jpeg)

And now we will initialize this graph to be the underlying graph of the GraphAlgo class instance:
```
        // Creating new GraphAlgo instance and intializing the DiGraph we created earlier to be this class graph
        graph_algo=GraphAlgo(graph)
```
After the intializing, the graph_algo points to the graph objects, and every method we will aply on the graph_algo will be
implemented on the DiGraph instance "graph".



**short_path**

This method is divided into two steps, the first:

This method receives two integers as keys for source and dest nodes in a graph, the method iterates through the nodes of the graph changing their
tag value to max value, then sets the tag value of the source node to 0. Adding the source node to a priority queue that sorts the nodes by their
tag value in an ascending order. Then iterates through the first node in the priority queue neighbors. If the neighbors tag value is higher then the
neighbor who reached them plus the weight of the edge connecting them then the method sets the neighbors tag value and adds it to the graph.
After the process the first node in the queue is removed. When the queue is empty the method checks the tag value of the dest node, if it equals
to max value then it means there is no path between the src and dest node so the method return -1, otherwise the function returns the tag value 
of the said node.

Here is a visual explanation of the first method:
Let's say we work on this graph the src node is 1 which marked as 'a' and the dest node is 5 which marked as 'b'.
After the first stage of the method, all of the nodes tag values will be max value besides that of the src node - who will have the value 0:

![1](https://user-images.githubusercontent.com/74153075/102720732-b7572480-42fe-11eb-9503-647435f3812d.jpeg)

After the iterating through the first level neighbors and updating their tag values the graph will be:

![2](https://user-images.githubusercontent.com/74153075/102720755-deadf180-42fe-11eb-92ff-0855566d54ac.jpeg)

Iterating through second level neighbors:

![3](https://user-images.githubusercontent.com/74153075/102720767-ef5e6780-42fe-11eb-975a-29801730dc4c.jpeg)

Third level:

![4](https://user-images.githubusercontent.com/74153075/102720773-fe451a00-42fe-11eb-9cd8-700a4d7cf959.jpeg)

and a fast progress of the stages:

![5](https://user-images.githubusercontent.com/74153075/102720794-216fc980-42ff-11eb-9437-3310cc11adcc.jpeg) 
![6](https://user-images.githubusercontent.com/74153075/102720793-1fa60600-42ff-11eb-813e-075298c4c44a.jpeg)
![7](https://user-images.githubusercontent.com/74153075/102720799-23d22380-42ff-11eb-9066-e2f3c683c3e7.jpeg)

And after the method iterates through all of the first nodes neighbors the end result will be:

![8](https://user-images.githubusercontent.com/74153075/102720796-22a0f680-42ff-11eb-9783-1ba780030372.jpeg)

And so the method will return the dest node tag value which is: 20.


second step:

After the the first stage of this method the tag values of all the nodes are updated to the path from src(which will be 0) to the dest (which will contain the dist). If the dest tag value is max value then there is no such path, returning null. If the tag value is a real number, then using a reverse graph of this graph ( reverse graph is a graph that all of it's edges are reversed) going from the dest node, checking who of it's neighbors has a tag value who is equal to the dest tag value minus the edge weight of them (minus the distance between them). After confirming the node who follow these terms, adding the same node to the list on the first place and doing the same process to the said node. At the end we reach the src node and return the list.

Then the method returns the values we reveived from both steps as a tuple - (dist - the weight of the dest node, list- the path from src to dest).

```
        // Using the shortestPath method - between the src node 2 to the dest node 1
        print(graph_algo.short_path(2,1))
```


Here is a visual example of how this method operates:
Let's operate this method on a simple graph:

![1](https://user-images.githubusercontent.com/74153075/102721303-8c6ecf80-4302-11eb-857e-fbcff889b341.jpeg)

After the first step of the method the graph would look like this:

![2](https://user-images.githubusercontent.com/74153075/102721302-8bd63900-4302-11eb-870b-9ec506608274.jpeg)

Starting from the dest node checking who is the neighbor who "gave" the dest node it's neighbor:

![3](https://user-images.githubusercontent.com/74153075/102721300-8bd63900-4302-11eb-8f32-d789dcc018fd.jpeg)

After finding the neighbor, going through the same process to the neighbor:

![4](https://user-images.githubusercontent.com/74153075/102721298-8b3da280-4302-11eb-8639-984f9ba8eaf1.jpeg)

Continuing with that process untill we reach the src node:

![5](https://user-images.githubusercontent.com/74153075/102721296-8aa50c00-4302-11eb-81c2-ff164b915f3e.jpeg)

![6](https://user-images.githubusercontent.com/74153075/102721295-8aa50c00-4302-11eb-8edb-f6aaf781c5aa.jpeg)

And finally reaching the src node after adding all the nodes we went through to the list:

![7](https://user-images.githubusercontent.com/74153075/102721291-8973df00-4302-11eb-8a26-7f4c46550773.jpeg)

Lastly the method return the path which is: 3 -> 2 -> 1 -> 4.



**connect_component**
This method receives node-id of a random node in the graph, and returns the SCC associated with the node. 
SCC - a graph is said to be strongly connected if every vertex is reachable from every other vertex. 
The idea behind this method is quite simple, creating a list and iterating through the neighbors of the node-id received in the method. Marking all
of the node's neighbors, and then adding their neighbor's and deleting them from the graph. Afterwards itererating through their neighbor-neighbors and so on... Repeating this cycle until the list is empty, and afterwards doing the same process to the group of edges of the node-id that connected **into** to the node and doing the same process only marking the nodes differently. After doing those two steps, iterating throught the graph node's checking which node's have been marked twice, if a node has been marked twice adding it to the list, and lastly return the list of node-ids.

```
        // Using the connect_component method on the node with the key 1
        print(graph_algo.connect_component(1))
```


**connect_components**

This method return a list of all the SCC of the graph in a form of list of lists, this method basically uses the connect_component on every node on the graph and saving each SCC in a list, and returning the list of all the SCC's.

```
        // Using the connect_components method
        print(graph_algo.connect_components())
```



**plot_graph**

Unlike the rest of the methods in this class, this method is quite simple - this method draws the graph using the matplotlib of python.
Simply iterating through the nodes of the graph, drawing each node according to it's **location** (in case the node doesn't have location,
the method gives the node a random location which is **relative** to the other nodes of the graph). Afterwards iterating through the edges of the 
graph and drawing them connecting the nodes. 

Here is an implementation of this method in a code and it's result afterwards:

```
        // Using the plot_graph method
        graph_algo.plot_graph()
``` 
The result:

![‏‏plot](https://user-images.githubusercontent.com/74153075/104137440-51156d00-53a5-11eb-8832-c466e50b8d2b.PNG)




