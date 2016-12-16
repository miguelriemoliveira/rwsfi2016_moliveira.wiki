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
In particular, there are two classes **Player** and **Team** are already done, are located in **rwsfi2016_libs**. They are the same for everyone.

We will include this library to access this code and extend the class **Player** with a new class which inherits from it, class **MyPlayer**. Class MyPlayer is code written by each of you on your cpp ros node.


# Classes, constructor and public atributes

Create a class _Player_, with a constructor which receives as argument an _std::string_.

```cpp
#include <iostream>                                                                                     

class Player
{
    public:

    Player(std::string name)
    {
        this->name = name;
    }


    std::string name;

    private:

};

int main()
{

    std::string player_name = "moliveira";
    //Creating an instance of class Player
    Player player(player_name);

    std::cout << "Created an instance of class player with public name " << player.name << std::endl;
}
                                                                                   
```

# Private attributes and accessors

```cpp
#include <iostream>

class Player
{
    public:

    //Constructor with the same name as the class
    Player(std::string name) { this->name = name;}

    //Set team name, if given a correct team name (accessor)
    int setTeamName(std::string team)
    {
        if (team=="red" || team=="green" || team=="blue")
        {
            this->team = team;
            return 1;
        }
        else
        {
            std::cout << "cannot set team name to " << team << std::endl;
            return 0;
        }
    }

    //Gets team name (accessor)
    std::string getTeam(void) {return team;}
    
    std::string name; //A public atribute

    private:
    std::string team;
};

int main()
{
    //Creating an instance of class Player
    Player player("moliveira");
    player.setTeamName("red");
                                                                                                        
    std::cout << "player.name is " << player.name << std::endl;
    std::cout << "team is " << player.getTeam() << std::endl;
}

```

## Function overload and function argument default values

```cpp
#include <iostream>

class Player
{
    public:

    //Constructor with the same name as the class
    Player(std::string name) { this->name = name;}

    int setTeamName(int team_index = 0 /*default value*/)
    {
        switch (team_index)
        {
            case 0: 
                return setTeamName("red"); break;
            case 1: 
                return setTeamName("green"); break;
            case 2: 
                return setTeamName("blue");  break;
            default: 
                std::cout << "wrong team index given. Cannot set team" << std::endl; break;
        }
    }

    //Set team name, if given a correct team name (accessor)
    int setTeamName(std::string team)
    {
        if (team=="red" || team=="green" || team=="blue")
        {
            this->team = team;
            return 1;                                                                                   
        }
        else
        {
            std::cout << "cannot set team name to " << team << std::endl;
            return 0;
        }
    }

    //Gets team name (accessor)
    std::string getTeamName(void) {return team;}
    
    std::string name; //A public atribute

    private:
    std::string team;
};

int main()
{
    //Creating an instance of class Player
    Player player("moliveira");
    player.setTeamName("red");
    player.setTeamName(2);
    std::cout << "player.name is " << player.name << std::endl;
    std::cout << "team is " << player.getTeamName() << std::endl;

}
```

# Class inheritance, passing arguments to superclass constructor

```cpp

class Player 
// ... (hidden for better visualization)

//Class myPlayer extends class Player
class myPlayer: public Player
{
    public: 
                                                                                                        
    myPlayer(std::string name, std::string team): Player(name)
    {
        setTeamName(team);
    }
};

int main()
{
    //Creating an instance of class Player
    myPlayer my_player("moliveira","green");
    std::cout << "my_player.name is " << my_player.name << std::endl;
    std::cout << "team is " << my_player.getTeamName() << std::endl;
}


```

# Namespaces

We can use namespaces to group functions, classes, variables, etc under a common name.

For example, all opencv stuff is under the namespace _cv::_

In the following code, we created our own namespace. In addition, we are using a _shortcut_ to the namespace _std_

```cpp

#include <iostream>

using namespace std;                                                                                    

namespace rws2016_moliveira
{

class Player /*hidden for better visualization*/

//Class myPlayer extends class Player
class myPlayer: public Player /*hidden for better visualization*/

} //end of namespace rws2016_moliveira
                                                                                                        
int main()
{
    //Creating an instance of class Player
    rws2016_moliveira::myPlayer my_player("moliveira","green");
    cout << "my_player.name is " << my_player.name << endl;
    cout << "team is " << my_player.getTeamName() << endl;                                              
}
```

# _std::vector_, _boost::shared_ptr_, templates and references

A class team should contain a list of players.

```cpp

#include <iostream>
#include <vector>
#include <boost/shared_ptr.hpp>

using namespace std;                                                                                    

namespace rws2016_moliveira
{

class Player /*hidden for better visualization*/

//Class myPlayer extends class Player
class myPlayer: public Player /*hidden for better visualization*/

class Team
{
    public: 

    //Team constructor
    Team(string team, vector<string>& player_names)
    {
       name = team; 

       //Cycle all player names, and create a class player for each
       for (size_t i=0; i < player_names.size(); ++i)
       {
           //Why? Copy constructable ...
           boost::shared_ptr<Player> p(new Player(player_names[i]));
           p->setTeamName(name);
           players.push_back(p);
       }
    
    }

    void printTeamInfo(void)
    {
        cout << "Team " << name << " has the following players:" << endl;

        for (size_t i=0; i < players.size(); ++i)
            cout << players[i]->name << endl;
    }
    
    string name;
    vector<boost::shared_ptr<Player> > players;
};  

} //end of namespace rws2016_moliveira

int main()
{
    //Creating an instance of class Player
    vector<string> players;
    players.push_back("moliveira");
    players.push_back("vsantos");
    players.push_back("pdias");

    rws2016_moliveira::Team team("green", players);
    team.printTeamInfo();
} 
    
```