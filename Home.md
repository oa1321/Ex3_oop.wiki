# Welcome to the Ex3_oop wiki!

## algo explention

### sp - we used dijkstra algorithem for finding the shortest path running time is O(e + n*n) 
time complexity cam be lower if we used fib heap to O(e + n*log n)
n is number of nodes and e is number of edges 

### tsp - we used all pairs shortest path with len and the path saved for each node, then we take  all permutasions of the nodes given and calc the path.
we take the minumum dist path and returns it take O(|v|^4 + N!), when v is amount of nodes in the graph and n is the size of the list given 


### center - usinig all paors shortest path we and returns the node with the min max dist in O(V^3) time 

## GUI - Test & problems

### common promblems

some promblems that can happan and how to fix - 

big graphs wont be shown good(like a big black spot)- the reason is that there is too much nodes and you just cant clearly sea them but they are indead there

algorithems not runing - can be one of the two - 

first- not suported types of input , if input is to long or short or not ints you will get an error message box, untill you closed it you will not be able to do anything in the GUI

second - wrong input , nodes are not exist , you will not get an error message , you will get an info one with the ditels , dint forget to close the message box!

cant press things - probbly the gui didnt finished an algo or you didnt closed a message box

### algo test images

python times- 

100 nodes-

    shortest path -  0.0037876999999999997 sec
    center - 0.15819149999999998 sec
    tsp - 0.2513229 sec

1000 nodes-

    shortest path - 0.13388509999999998 sec
    center -  160.54462949999999
    tsp - 213.672673 sec

5000 nodes - 
    shortest path - 2.9019657 sec
    center - a lot
    tsp - a lot
10000 nodes-

    shortest path - 11.3092824 sec
    center - a lot
    tsp - a lot
50000 nodes-

    shortest path - 416.26432090000003 sec
    center - a lot
    tsp - a lot
100000 nodes-

    shortest path - 1302.45940003 sec
    center - a lot
    tsp - a lot
1000000 nodes-

    shortest path - a lot 
    center - a lot
    tsp - a lot

sp test graph - 

[[https://github.com/oa1321/Ex3_oop/blob/1ad7e68dea155337ce6dbb5ce9a416001e21e1a3/sp.png|alt=octocat]]

center test graph - 

[[https://github.com/oa1321/Ex3_oop/blob/1ad7e68dea155337ce6dbb5ce9a416001e21e1a3/center.png]]

Gui - 

[[https://github.com/oa1321/Ex3_oop/blob/cfb21ed7b3ffac8cfad853ff5f76e7ec8f250e4d/gui.png]]
## libaries and installsion requirements 

### libaries

umitest
tkinter
time
random 
json 
itertools
typing

### how to download

if you have python3 you shood have all the liberis, but if one them is not exist use [pip install] command 
