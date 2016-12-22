Things we can talk about ...

# ros nodelets

* What are nodelets
* Shared memory versus copying and transfering
* Serialization and deserialization (marshalling / unmarshalling)
* The nodelet manager
* A structure of a nodelet
  * virtual void onInit() must be implemented (its just like our play function!!!)
  * The class constructor should be free of any code
* Caveats: 
  * Code is more complex to write and read
  * Debuggind is more complex
  * One should implement a node and nodelet architecture, so its more complex also from this standpoint

Interesting links:

http://wiki.ros.org/nodelet

http://wiki.ros.org/nodelet/Tutorials/Running%20a%20nodelet

http://wiki.ros.org/nodelet/Tutorials/Porting%20nodes%20to%20nodelets

## An example of using nodelets: The RACE Object Perception System

Why we used nodelets: [leveldb](https://github.com/google/leveldb) 

http://project-race.eu/ (check the videos)

http://race.informatik.uni-hamburg.de/wordpress/wiki/index.php/Race_object_perception#How_to_run_the_system

A template for a node and nodelet architecture

http://code.ua.pt/projects/raceua/repository/

A complex example of a nodelet, race_3d_object_tracking (go to race_object_perception system)

A dynamic conputation graph, object perception pipelines

Videos of the RACE object perception system

https://www.youtube.com/watch?v=L8FXJxOC8Jc

https://www.youtube.com/watch?v=PpmsNQPwC-Q

https://www.youtube.com/watch?v=QLBTZCzSt6U

Videos on the Desktop also

# RViz Interactive Markers

https://github.com/miguelriemoliveira/OccludedObjectRecognition


# ROS Actions

http://wiki.ros.org/actionlib

Architecture 

http://wiki.ros.org/actionlib/DetailedDescription

## Example project Amazon Challenge 

https://github.com/miguelriemoliveira/amazon-inesc

segment_bin action

Action server:

https://github.com/miguelriemoliveira/amazon-inesc/blob/master/amazon_object_segmentation/src/segment_point_cloud_from_bin.cpp

Action client: 

https://github.com/miguelriemoliveira/amazon-inesc/blob/master/amazon_object_segmentation/src/test_segment_bin.cpp


# Other projects where I have worked that used ROS intensively

## Project ATLASCAR 

I forgot to mention this yesterday! It also followed people, but usually it frightened them :).

https://www.youtube.com/watch?v=GOEMSm1R-OM

https://www.youtube.com/watch?v=J2Nlaf0a_uQ

## Project STAMINA 

The contex of STAMINA, Spatial change detection. 

Usage of octrees and octomaps, why are they interesting.

Related to occupation grids but in 3D and optimized

https://www.youtube.com/watch?v=clsicKzS9tQ

https://www.youtube.com/watch?v=KdmBYQZoStQ

## Project SEV

Visual odometry and accumulation of point clouds using a stereo system

https://github.com/miguelriemoliveira/RustBot

https://www.youtube.com/watch?v=YHOP_ZTWOBQ
