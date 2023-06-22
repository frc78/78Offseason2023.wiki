To use AdvantageKit to it's full advantage, we use a plugin called gversion. This plugin creates a file that contains git information, such as current branch, git hash, and it's dirtyness (whether the latest changes are pushed or not). This is then logged in the AdvantageKit log file which we can then use to revert to the exact code we used when we logged that file.

The problem arises, however, when we try to build this repository for the first time. Since the BuildConstants file is being ignored by git (intentionally), when we try to build the repository, we run into a compile error since there are lines that use the BuildConstants file, yet that file hasn't been create yet because the code has never been built. So, we must take a few steps, only for the first build, to mitigate this.

First, navigate to the Robot.java file

Next, navigate to line 27. Here you should find a comment saying "TODO COMMENT OUT FROM HERE"
A few lines later, on line 44, you should find another comment saying "TO HERE"

Select all of the lines from the first comment to the second comment, and hit `ctrl + /` to comment everything out

![Comment out these lines!](https://i.imgur.com/FMFWV1J.png)

Now run the build.

![Build the code!](https://i.imgur.com/DM00PJP.png)

After it succeeds, **BE SURE TO UNCOMMENT THE CODE YOU JUST COMMENTED!**

And that's it!

A few common issues you may encounter:
* Make sure you are connected to the internet. The plugins and libraries are automatically downloaded upon build and a lack of connection can cause errors
* Git might not be installed. Make sure that you full installed Git
* If you did not restart Visual Studio Code after installing Git, you must restart it
* Make sure you are building just the code and not deploying to the robot, or it will not work due to lack of connection