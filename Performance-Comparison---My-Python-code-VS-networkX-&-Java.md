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

![‏‏Performance Comparison](https://user-images.githubusercontent.com/74153075/104140068-28e33980-53b8-11eb-8d16-0a3e3ffe3445.PNG)

**My-Python-Code results:**

![‏‏PythonMyCode](https://user-images.githubusercontent.com/74153075/104140224-10275380-53b9-11eb-956d-04f02607311e.PNG)

**My-Java-Code results:**

![JavaMyCode](https://user-images.githubusercontent.com/74153075/104140222-0f8ebd00-53b9-11eb-817f-ba7bd728db59.PNG)


**Python-NetworkX-Library results:**

![‏‏NetworkX](https://user-images.githubusercontent.com/74153075/104140225-10bfea00-53b9-11eb-91b6-f9f1038e4e7f.PNG)

**Conclusion**:
As you can see the best overall performance for the method short_path is the networkX method. But the overall times for all the other methods conclude
undoubtedly that ruuning-time-wise java is more efficient then python.
