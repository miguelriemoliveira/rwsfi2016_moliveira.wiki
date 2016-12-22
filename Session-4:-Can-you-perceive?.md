# Introduction

Ver aqui como subscrever point clous e converter para pcl::Pointcloud

https://github.com/miguelriemoliveira/RustBot/blob/master/rustbot_accumulate_point_clouds/src/accumulatepointcloud.cpp#L26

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

1. MyPlayer should provide a service /object/moliveira to be called by the referee (this was done yesterday)
2. Explain the code of the referee and add the periodic call of the service
3. Listen to the point cloud **/object_point_cloud**, periodically published by the referee (or by someone following his mandate). Check this for point cloud conversions https://github.com/miguelriemoliveira/RustBot/blob/master/rustbot_accumulate_point_clouds/src/accumulatepointcloud.cpp
4. Upon receiving a service request, the player should respond with the name of the object shown in the last point cloud published by the referee

# Image processing as well 

I do not think we have time but if we do we can try it out

For **sensor_msgs::Image** to opencv mat structures check this
https://github.com/miguelriemoliveira/amazon-inesc/blob/master/amazon_object_segmentation/src/test_segment_bin.cpp

line 82

