Yes! We're finally here. Let's see the project in action.

But, uhhh. Yeah, you know. First:

   * Let's fix our main method.
   * Let's compile the engine.
   * Let's execute it!
   * The magic of Makefile.

## Let's fix our main method

First, we gotta fix our **main.cpp**. Remember that commented line?
Time to change it.

This is how your file gotta be.

```
#include "gs2d_engine/concrete/game.hpp"
#include "my_scene.hpp"

int main(){
   gs::Game game(800, 600, "MyApp");
   game.game_start(new MyScene());
}
```

## Let's compile the engine

So, for it to work, we need the engine to be compiled first. It's no hard
work to make this happen, though.

Go to the root of the project, through terminal, and do the following command.

```
make
```

Some messages may show up, but if they start with "g++" or "ar", it's all fine.
This is what it may look like.

![Compiling the engine](https://github.com/murilobnt/gs2d_engine/blob/master/markdown_assets/tutorial/executing/ss1.png)

All cool?

## Let's execute it!

Time has come! Go to *your_project*, the root of it, via terminal still,
and, once again:

```
make
```

This is how it may go like.

![Compiling the project](https://github.com/murilobnt/gs2d_engine/blob/master/markdown_assets/tutorial/executing/ss2.png)

No errors? Neat! Now we just gotta execute it by:

```
./bin/your_app
```

This is the result.

![Result](https://github.com/murilobnt/gs2d_engine/blob/master/markdown_assets/tutorial/executing/ss3.png)

... Tada!

## The magic of Makefile

This is what the Makefile I've put into *your_project* is doing:

   - It sets include paths to both gs2d/include and your_project/include.
   - It compiles your source code (under *src*) into objects.
   - It links these objects with the gs2d.a static library under *gs2d/lib* and
   create the executable.

[Home](https://github.com/murilobnt/gs2d_engine/wiki)

<p align="right">
<a href="https://github.com/murilobnt/gs2d_engine/wiki/Tutorial:-TimeHandlers">Next: Tutorial: TimeHandlers</a>
</p>