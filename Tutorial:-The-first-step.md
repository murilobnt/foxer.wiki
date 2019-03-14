So, here we are. This is the first tutorial about the project itself.
Finally, huh?

In this tutorial, we'll be starting your project.
You might be expectating this already, so there are some things we need to
know first.

   * Let's erase what's inside of sample
   * The App object: What does it do?
   * The App object: What is it missing?

## Let's erase what's inside of sample

When you download this project, there must be a directory, called sample.
The example is already coded in there, so, before we start, I'm going to ask
you to remove the following files:

   - *include/my_scene.hpp*
   - *src/main.cpp*
   - *src/my_scene.cpp*

## The App object: What does it do?

If you've read the SFML tutorial, you might have run into something like:

```
int main(){
   // create the app window.
   // create entities.

   while (window.isOpen()) {

      // handle events

      // do stuff like character movement

      window.clear();

      // draw entities

      window.display();

   }   
}
```

And it works pretty well! I've, basically, done an university project with only
this.
But it will eventually reach a point where the project is too big and you'll
have to lose some time in order to organize everything.

People prefer to use a wardrobe instead of a single big drawer to keep their
clothes organized. Shouldn't be different when building an game or an
application, right?
This' the thought what made me code this project.

The app object is responsible for providing a structure to handle the app's
 processing cycle. Framerate, which is something you might take some time to
  apply to your project, is a simple argument you pass through its constructor.

So, now, let's create our main. At the root of the project, go to
*your_project/src* and create a file called **main.cpp**. This is what you'll
 put in there.

```
#include "gs2d_engine/core.hpp"

int main(){
   gs::App app(200, 200, "Sample SFML");
   //app.app_start();
}
```

Have you noticed the "app.app_start()" is commented? That's because there's
something missing there (an argument).

## The App object: What is it missing?

Since App controls the app cycle, it can't be responsible for what the
app itself (entities, event handling, entities drawing, etc.) does, so we need
something else to do those things. This something else is called **Scene**.

That's what is missing to our main. We need a starting scene to our app.
And that's what we'll be doing in the next tutorial.

[Home](https://github.com/murilobnt/gs2d_engine/wiki)

<p align="right">
<a href="https://github.com/murilobnt/gs2d_engine/wiki/Tutorial:-Coding-the-first-scene">Next: Coding the first scene</a>
</p>
