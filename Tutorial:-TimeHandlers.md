Fear not! TimeHandlers are here to make our lives
easier when we try to handle time.

This is the content of this page.

   * What and why?
   * How?
   * Code example

## What and why?

### What

> Note: TimeHandler has an empty constructor, so you don't need to write a
constructor for your scene only to create the instance of your TimeHandler.
Do it in start() :D

**TimeHandler** is an object you can use to control timed
events of your scene. It works alongside the **ClockHandler**,
which is a member of **Game**.

Here's what you can do with it.

   * Set the updating rate of the time handler, through
   constructor.
   * Check if it's time to update something.

There are still some other stuff you can call, but you don't really need to
bother with them in normal situations.

In other words...

   ```
   TimeHandler(sf::Time update_rate);
   bool time_to_update();
   ```

### Why

Time handling in "raw" C++ SFML applications can be some trouble (I've done
so many wrong things before I knew how it works). These are some things it
can happen:

   * Bloated code, leading to lower maintainability.
   * More sf::Clock instances than needed.
   * Code replication. Different time handling segments are, pretty much,
   handled with the same code structure.

## How?

You will add a TimeHandler in a scene.

   * Include from *gs2d_engine/concrete/time_handler.hpp*.
   * Put a TimeHandler as a member of it.
   * Instance it at *start()*, giving the update rate (sf::Time) through constructor.
   * Add the instance to the vector time_handlers (protected member of Scene), in *start()*.
   * Check, in *update()*, if the method *time_to_update()* of your TimeHandler returns true.
   * Do something when it's time to update something.

## Code example

In this example, I make the big green circle of SFML's example move right
in every 2 seconds.

### Code

#### my_scene.hpp

```
#ifndef MY_SCENE_HPP
#define MY_SCENE_HPP

#include <SFML/Graphics.hpp>

#include "gs2d_engine/concrete/time_handler.hpp"
#include "gs2d_engine/abstract/scene.hpp"

class MyScene : public gs::Scene {

private:
    sf::CircleShape circle;

    gs::TimeHandler circle_movement_th;

public:
    void start();
    void update();

    void handle_event(sf::Event event, sf::RenderWindow& screen);
    void draw_entities(sf::RenderWindow& screen);

};

#endif
```

#### my_scene.cpp

```
#include "my_scene.hpp"

void MyScene::start(){
   circle = sf::CircleShape(100.f);
   circle.setFillColor(sf::Color::Green);

   circle_movement_th = gs::TimeHandler(sf::seconds(2)); // create an instance
   time_handlers.push_back(&circle_movement_th); // add it to the vector of scene
}

void MyScene::update(){
    // check if it's time to move
    if(circle_movement_th.time_to_update())
        circle.move(sf::Vector2f(5, 0)); // move the circle right
}

void MyScene::handle_event(sf::Event event, sf::RenderWindow& screen){

}

void MyScene::draw_entities(sf::RenderWindow& screen){
   screen.draw(circle);
}
```

### Result

The following screenshots shows the initial (< 2 seconds runtime) state of the
application and the state after some pairs of seconds, respectively.

<p align="center">
<img src="https://github.com/murilobnt/gs2d_engine/blob/master/markdown_assets/tutorial/time/ss1.png" width=40%>
<img src="https://github.com/murilobnt/gs2d_engine/blob/master/markdown_assets/tutorial/time/ss2.png" width=40%>
</p>

[Home](https://github.com/murilobnt/gs2d_engine/wiki)