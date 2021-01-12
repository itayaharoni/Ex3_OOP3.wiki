Here are some performance comparison between my code in python against my code in java and NetworkX-python library.
The tests were performed on various graphs, their aim is to determine whose code is the most efficient - running-time-wise:

- G1 - First graph - 10 vertices and 80 edges. 
- G2 - Second graph - 100 vertices and 800 edges. 
- G3 - Third graph - 1,000 vertices and 8,000 edges. 
- G4 - Fourth graph - 10,000 vertices and 80,000 edges. 
- G5 - Fifth graph - 20,000 vertices and 160,000 edges. 
- G6 - Sixth graph - 30,000 vertices and 240,000 edges. 

The tests were implemented on the methods:

- short_path - My-Python-Code x My-Java-Code x Python-NetworkX-Library
- connect_component -  My-Python-Code x My-Java-Code
- connect_components -  My-Python-Code x My-Java-Code

**Notes:**

* The connectivity tests weren't performed on the NetworkX library since they simply don't have that function in their arsenal.

* The tests were performed on the same graphs, the results are the average result performed on arbitrary values of nodes in the graph.

* The running time results are being displayed in seconds.

* The tests were performed on a laptop with the following specifications:

 -Intel Core I5-8250U CPU, 1.60~1.80 Ghz.

 -8GB of RAM.

 -256 GB of SSD HardDisk.

 -Windows 10 Pro.



**The results:**

Graph comparison:

![‏‏GraphComparision](https://user-images.githubusercontent.com/74153075/104310730-d51e4080-54dc-11eb-8c8d-93f886870683.PNG)


Detailed in a table:

![Comparision1](https://user-images.githubusercontent.com/74153075/104309778-5c6ab480-54db-11eb-82c6-f343908c7e78.PNG)

**My-Python-Code results:**

![Comparision2](https://user-images.githubusercontent.com/74153075/104309779-5d034b00-54db-11eb-862f-f12a2e7e3118.PNG)

**My-Java-Code results:**

![Comparision4](https://user-images.githubusercontent.com/74153075/104309775-5bd21e00-54db-11eb-965e-cf659be164b3.PNG)

**Python-NetworkX-Library results:**

![Comparision3](https://user-images.githubusercontent.com/74153075/104309772-5b398780-54db-11eb-840f-fee3e6150f15.PNG)

**Conclusion**:
As you can see the best overall performance for the method short_path is the networkX method. But the overall times for all the other methods conclude
undoubtedly that ruuning-time-wise java is more efficient then python.
