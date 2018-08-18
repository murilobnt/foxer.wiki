**Scenes** are an abstraction that helps you on coding your application. 
You only need to implement its methods, pass it to 
**game.game_start(Scene* first_scene)** and it's all good.

# What?

A **Scene** can be understand as a state of your application.

# Why?

For example, let's suppose a game with a Menu, a minigame and
the game itself. Even though the game cycle remains the same
(process events, draw entities...), the components of a scene
are different from the components of the other ones.