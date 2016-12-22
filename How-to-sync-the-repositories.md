# To sync your local repository with github

```bash
roscd rwsfi2016_<you name>
git commit -a -m "your commit message"
git push
```

# To update all repositories from all other players plus referee, libs, msgs, etc

```bash
roscd rwsfi2016_moliveira
./pull_all.py
```

# To clone all repositories from all other players plus referee, libs, msgs, etc

This should be done only once to clone the repos. Then do the update above. First you must manually clone the rwsfi2016_moliveira because that's where the script is

```
cd catkin_ws/src
mkdir rwsfi2016 
cd rwsfi2016
git clone https://github.com/miguelriemoliveira/rwsfi2016_moliveira.git
```

Now you can update as described above

# To compile all programs

Just put this in your .bashrc

```bash
alias cc='catkin_make --directory ~/catkin_ws -j8'
```

and then you can use the **cc** alias
