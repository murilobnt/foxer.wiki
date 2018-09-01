Here we are: You casually looked through the project and
haven't done anything with it yet. If this is your situation, fear not!
We'll go through this, step by step.

So, the first things you want to do is:

-   Download this repo.
-   Install its dependencies.

Simple, huh? Depends, heh.

## Download this repository

### [ZIP](https://github.com/murilobnt/gs2d_engine/archive/master.zip)

You can click this section's name to download this project's ZIP. It will be
the same as clicking the "Download ZIP" button as shown the screenshot :D.

![Download ZIP](https://github.com/murilobnt/gs2d_engine/blob/master/markdown/assets/tutorial/start/ss1.png)

### GIT clone

You can get this repository by pulling it with GIT. This part of the tutorial
will require you to go to the terminal. If you need help with it, this  [article](https://www.digitalocean.com/community/tutorials/basic-linux-navigation-and-file-management)
may be able to help you with it.

-   Install GIT, if you don't have it installed.

   ```
   sudo apt install git
   ```
-   Then, clone the project in a directory you want it to be.

   ```
   git clone https://github.com/murilobnt/gs2d_engine.git
   ```

And... donezo!

## Install dependencies

This project, as shown in the main readme, has three dependencies.

-   [GCC](http://gcc.gnu.org).
-   [SFML](https://www.sfml-dev.org).
-   [Google Test](https://github.com/google/googletest).
-   [LCOV](http://ltp.sourceforge.net/coverage/lcov.php)

Through terminal, you can do the following to install GCC and SFML:

```
sudo apt install g++
sudo apt install libsfml-dev
sudo apt install lcov
```

Terminal usually makes life simple (especially for those without OP
machines, hehe). Google Test will require some extra
work to install, and that's what I'll be documenting next page. You
can choose not to download Google Test, because you can still compile
and use the library without it. But you won't be able to run the tests
if so. And, if you don't install Google Test, there's not much point
on installing lcov.

[Home](https://github.com/murilobnt/gs2d_engine/wiki)

<p align="right">
<a href="https://github.com/murilobnt/gs2d_engine/wiki/Insight:-Installing-Google-Test">Next: Insight: Installing Google Test</a>
</p>
