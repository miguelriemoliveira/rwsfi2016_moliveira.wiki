# Introduction

In this last session, the goal is to make our player be able to identify objects from 3D point cloud data. 
This recognition operation is to be done only when requested by the referee. If the player succeeds, the team will be given a bonus score.

The referee will select a random player to answer the question. 

We will use four objects from the [washigton rgbd dataset](https://rgbd-dataset.cs.washington.edu/dataset.html).

1. A banana
![banana](https://github.com/miguelriemoliveira/rwsfi2016_moliveira/blob/master/pcd/banana.png)
2. A tomato
![tomato](https://github.com/miguelriemoliveira/rwsfi2016_moliveira/blob/master/pcd/tomato.png)
3. An onion
![tomato](https://github.com/miguelriemoliveira/rwsfi2016_moliveira/blob/master/pcd/onion.png)
4. A soda can
![soda_can](https://github.com/miguelriemoliveira/rwsfi2016_moliveira/blob/master/pcd/soda_can.png)

These objects are given as point clouds and it will be the players who will have to process the data and respond to the referee.

Next, we define the steps necessary to implement this.

1. Listen to the point cloud **/object_point_cloud**, periodically published by the referee
2. MyPlayer should provide a service /object/moliveira to be called by the referee
3. Upon receiving a service request, the player should respond with the name of the object shown in the last point cloud published by the referee