If you are here, then you might be a fan of testing, right?

This will be a shorter tutorial though.

# Installing and adapting the makefile

* Step 1: Clone or download the repository at [Google Test GitHub](https://github.com/google/googletest);
* Step 2: Build it following [this](https://github.com/google/googletest/tree/master/googletest#build);
* Step 3: In the makefile at the root of the GS2D Engine project, change the value of the variable GTDIR to the relative path to Google Test at your PC.
* Step 4 (if needed): Change the value of the variable GTLIB if the libgtest.a is not at the root of googletest.

# Compiling the tests

At the root of the GS2D Engine project, do the following command, through terminal:

```
make tests
```

If everything goes well, the tests executable must be at *gs2d/test/bin*.

[Home](https://github.com/murilobnt/gs2d_engine/wiki)

<p align="right">
<a href="https://github.com/murilobnt/gs2d_engine/wiki/Insight:-Important-concepts">Next: Insight: Important concepts</a>
</p>
