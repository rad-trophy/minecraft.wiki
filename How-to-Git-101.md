First complete the [Getting Started](https://github.com/rad-trophy/minecraft/wiki/Getting-started) page.


##Working Directory
The working directory is the folder of files that the command line is currently working with. The command for changing this folder is "cd" as in "choose directory"

In cygwin, it is done like this (just make the path the actual path to the server folder):
```shell
cd /cygdrive/c/Users/user_name/whatever/.../minecraftserver
```
##Pulling
Pulling is easy. If you have already set everything up, it can be done like this (provided you are in the correct working directory)
```shell
git pull
```
Pull anytine you want to update your local files (imagine pulling changes from the cloud) and before running the server.
##Commits
Imagine a commit being a set of changes that you made that you want to finalize. In a minecraft server sense, it is just a way of saying, "these are the changes I made to the world over this period of time".

Making a commit can be done like this (first setup your working directory in cygwin)
```shell
# Make the time in the format YYYY-MM-DD-24HR
git commit -a -m "2017-01-09-0917" # This is January 9, 2017 at 9:17am
```
The `-a` flag selects all the changed files.

The `-m` flag tells git that you have a message to go along with your changes.
##Pushing
Pushing is overwriting your changes to the "cloud".  You have to have at least one commit finalized on your computer to push. 

Make sure your working directory is correct:

```shell
git push
```

##Branches
who even cares