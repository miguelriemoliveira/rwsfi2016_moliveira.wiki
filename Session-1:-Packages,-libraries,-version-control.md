# Create a folder for the workshop

In you catkin workspace, create a folder which will contain all the code for the workshop

```bash
mkdir ~/catkin_ws/src/rwsfi2016
```

# Create a git hub repository and clone

Go to [https://github.com/](https://github.com/) and sign in. Create your first repository, naming of the repository should be: 

    rwsfi2016_<f><lastname>

assuming if you are called **f**irstname **lastname**. 
In my case, **M**iguel **Oliveira**, I created the repository rwsfi2016_moliveira.

Now you can clone the repository (check in your github page the url of your repo)
   
    cd ~/catkin_ws/src/rwsfi2016
    git clone https://github.com/miguelriemoliveira/rwsfi2016_moliveira.git

Don't forget to change the name of the repository to yours.

Add a .gitignore file from [here](https://github.com/github/gitignore/blob/master/ROS.gitignore)

# Create a ROS package inside the repository

```bash
cd ~/catkin_ws/src/rwsfi2016/rwsfi2016_moliveira
catkin_create_pkg player_moliveira std_msgs rospy roscpp tf
```

package should be named player_flastname, if you are called **f**irstname **lastname**. _std_msgs rospy roscpp_ are other ros packages from which our package depends. Others may be added later, but its better to always put these from the start (thumbs rule).

# Sync your git repo

Now that we have created a new ROS package inside the repository, we should synchronize our local copy with the master version.

```bash
cd ~/catkin_ws/src/rwsfi2016/rwsfi2016_moliveira
git status
git add player_moliveira
git status
git commit -m "Added a ros package"
git push
```  

# Creating a ros node and compiling

first lets create a file:

    roscd player_moliveira/src
    touch player_moliveira_node.cpp

and paste the following inside the file:

```cpp
#include <iostream>
    
int main()
{
    std::cout << "Hello world" << std::endl;           
    return 1;                                                      
}
```

Editing _CMakeLists.txt_, compiling with _catkin_make_ and executing with _rosrun_


# Inheriting class player and class team, 

We will use c++ functionalities to create the code for our game. 
In particular, there are two classes **Player** and **Team** are already done, are located in **rwsfi2016_libs**. They are the same for everyone. This is done so that everyone plays by the same rules and so that we may reuse code.

We will include this library to access this code and extend the class **Player** with a new class which inherits from it, class **MyPlayer**. Class MyPlayer is code written by each of you on your cpp ros node.

Explain class [player](https://github.com/miguelriemoliveira/rwsfi2016_moliveira/blob/master/rwsfi2016_libs/include/rwsfi2016_libs/player.h)

Explain class [team](https://github.com/miguelriemoliveira/rwsfi2016_moliveira/blob/master/rwsfi2016_libs/include/rwsfi2016_libs/team.h)

# Creating a class **MyPlayer**


