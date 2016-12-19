# Select your team

Add you repository to the [list of players](https://github.com/miguelriemoliveira/rwsfi2016_moliveira/wiki/List-of-Players-and-Teams), and pick a team. You should be able to edit the wiki so go ahead and add your player's name and the your repository's github url.

Explain the **pull_all.py** for syncing all the repos.

# Moving a player around

We will use several methods from class [Player](https://github.com/miguelriemoliveira/rwsfi2016_moliveira/blob/master/rwsfi2016_libs/include/rwsfi2016_libs/player.h)

Explain how ros tf's work

1. Use the **void warp(double X, double Y)** method from class **Player**
2. Use the **void move(double displacement, double turn_angle)** method from class **Player**
3. Check the **StampedTransform getPose(double time_to_wait=DEFAULT_TIME)**

# Implement a custom player behaviour

The idea is to extend the virtual method play() by implementing your own play() function.

Try to implement different behaviours:

1. Follow the team leader
2. Stay inside the arena
3. Hunt closest prey
4. Flee from closest hunter

# Launching all the players at once

1. Explain the launch file

# Visualization

1. Using RVIZ
