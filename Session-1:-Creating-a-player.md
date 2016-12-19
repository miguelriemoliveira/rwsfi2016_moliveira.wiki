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

**You should always replace the instructions with your name.**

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
    touch player_moliveira.cpp

and paste the following inside the file:

```cpp
#include <ros/ros.h>

int main(int argc, char **argv)
{
  ros::init(argc, argv, "my_first_ros_node");
  ROS_INFO("Hello world from node");
  ros::spin();
}
```

1. Editing _CMakeLists.txt_
2. Compiling with _catkin_make_ 
3. Executing with _rosrun_
4. An alias in .bashrc with cc?

# Inheriting class player and class team

We will use c++ functionalities to create the code for our game. 
In particular, there are two classes **Player** and **Team** are already done, are located in **rwsfi2016_libs**. They are the same for everyone. This is done so that everyone plays by the same rules and so that we may reuse code.

We will include this library to access this code and extend the class **Player** with a new class which inherits from it, class **MyPlayer**. Class MyPlayer is code written by each of you on your cpp ros node.

1. Class [player] (https://github.com/miguelriemoliveira/rwsfi2016_moliveira/blob/master/rwsfi2016_libs/include/rwsfi2016_libs/player.h) contains a basic set of funcionalities for each player

2. Class [team](https://github.com/miguelriemoliveira/rwsfi2016_moliveira/blob/master/rwsfi2016_libs/include/rwsfi2016_libs/team.h) contains a list of players on the team along with additional team related funcionalities

# Creating a class **MyPlayer**

1. Use the previously created **player_moliveira.cpp** file (jusr erase the previous code).
2. Class **MyPlayer** inherits from class **Player**
3. Class **MyPlayer** should implement the virtual method **void play(const rwsfi2016_msgs::MakeAPlay& msg)**. 
4. This is where the intelligence of the player is defined, i.e., the unique behaviour.

An example you can copy paste to your cpp file:

```cpp
/* _________________________________
   |                                 |
   |           INCLUDES              |
   |_________________________________| */
#include <ros/ros.h>
#include <rwsfi2016_libs/player.h>

/* _________________________________
   |                                 |
   |              CODE               |
   |_________________________________| */
using namespace std;
using namespace ros;


/**
 * @brief MyPlayer extends class Player, i.e., there are additional things I can do with MyPlayer and not with any Player, e.g., to order a movement.
 */
class MyPlayer: public rwsfi2016_libs::Player
{
  public: 

    /**
     * @brief Constructor, nothing to be done here
     * @param name player name
     * @param pet_name pet name
     */
    MyPlayer(string player_name, string pet_name="/dog"): Player(player_name, pet_name){};

    void play(const rwsfi2016_msgs::MakeAPlay& msg)
    {
      //Custom play behaviour. Now I will win the game

      //Behaviour follow the closest prey
      move(msg.max_displacement, getAngleToPLayer(preys_team->players[0]));
    }
};


/**
 * @brief The main function. All you need to do here is enter your name and your pets name
 * @param argc number of command line arguments
 * @param argv values of command line arguments
 * @return result
 */
int main(int argc, char** argv)
{
  // ------------------------
  //Replace this with your name
  // ------------------------
  string my_name = "/moliveira";
  string my_pet = "/turtle";

  //initialize ROS stuff
  ros::init(argc, argv, my_name);

  //Creating an instance of class MyPlayer
  MyPlayer my_player(my_name, my_pet);

  //Infinite spinning (until ctrl-c)
  ros::spin();
}
```

# Compile and Test

To compile:

```bash
cd ~/catkin_ws/src && catkin_make -j8
```

launch roscore and create rosparams of teams:

```bash
roscore
rosparam set red ["/red_player1","/red_player2"]
rosparam set green ["/green_player1", "/green_player2", "/green_player3"]
rosparam set blue ["/moliveira","/blue_player2"]
```

Now launch your player:

```bash
rosrun player_moliveira player_moliveira
```


