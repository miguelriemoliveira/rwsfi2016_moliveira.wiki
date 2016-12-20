# Download other player's code

To use the other players code, we need to:

1. git clone all the reps
2. git pull all the reps (periodically)

There is a script in the repository rws2016_moliveira that does this automatically.

That means you have to git clone rws2016_moliveira mannualy

```
cd ~/catkin_ws/src/rws2016
git clone https://github.com/miguelriemoliveira/rws2016_moliveira.git
``` 

and then just call the script

```
cd ~/catkin_ws/src/rws2016/rws3026_moliveira
./pull_all.py clone
``` 

Will clone the reps from everyone

```
cd ~/catkin_ws/src/rws2016/rws3026_moliveira
./pull_all.py
``` 

Will pull all the reps

To compile, you know

```
cd ~/catkin_ws
catkin_make
``` 
# 



# Implement a custom player behaviour

Start hunting ... or fleeing? The idea is to extend the virtual method play() by implementing your own play() function. Try to implement different behaviors and see how they work out.

1. Follow the team leader
2. Stay inside the arena
3. Hunt closest prey
4. Flee from closest hunter