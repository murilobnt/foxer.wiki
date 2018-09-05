## Type

Abstract class

## Description

A **Scene** represents a state of your application, and
it's used on **Game**, through **SceneManager**, to
be executed.

## Include

gs2d_engine/abstract/scene.hpp

## Members

### Protected

| Member        | Type                          | Description                     |
| ------------- | ----------------------------- | ------------------------------- |
| time_handlers | std::vector&lt;TimeHandler\*> | The time handlers of the scene. |
| app_window    | sf::RenderWindow*             | The window of the application.  |

### Private

| Member        | Type           | Description                                                                                                                                  |
| ------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| scene_proxy | SceneProxy\* | The reference to the scene proxy of the application. It is important for the coder can change the current scene for another one inside the scene. |

## Methods

### Public

| Method              | Parameters                                | Special keywords | Return type | Description                                                                                                                                                                                                                                  |
| ------------------- | ----------------------------------------- | ---------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ~Scene              | **None**                                  | virtual          | Destructor. | Virtual destructor. This means allocated memory with the new operator can be freed on the child scene.                                                                                                                                       |
| start               | **None**                                  | virtual, = 0     | void        | Resources loading, like creating textures and setting sprites position. If you're not implementing the method reset_time_handlers in the child, I suggest to add every TimeHandler you may create to the vector time_handlers of this class. |
| update              | **None**                                  | virtual, = 0     | void        | Updating phase. The method to implement this function will be called every tick. e.g. a platform game where you constantly need to check if the player have been hit by an enemy.                                                            |
| draw_entities       | **None**                                  | virtual, = 0     | void        | Drawing phase. The method to implement this will be responsible to draw every drawable entity of the scene.                                                                                                                                  |
| handle_event        | sf::Event &event                          | virtual          | void        | The method to implement this function will tell how an received event will be handled. Using the EBControlableEntity class is recommended.                                                                                                   |
| on_exit             | **None**                                  | virtual          | void        | This will define what will happen once the user have exited the scene.                                                                                                                                                                       |
| change_scene        | Scene \*next_scene                        | **None**         | void        | This will change the current scene for another one. The new scene is passed through the parameter, and it is set into the scene manager, and used by the game.                                                                               |
| reset_time_handlers | ClockHandler &clock_handler               | **None**         | void        | Reset all the time handlers used in the scene, in time_handlers vector so they can be sycronized to the clock of the entire application.                                                                                                     |
| set_scene_manager   | SceneManager \*scene_manager              | **None**         | void        | Will set a new scene manager to the scene.                                                                                                                                                                                                   |
