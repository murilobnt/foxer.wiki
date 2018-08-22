## Type

Concrete class

## Description

A **Game**'s object is responsible for maintaining
the game cycle. It uses **SceneManager**, which
calls **Scene** functions.

## Include

gs2d_engine/concrete/game.hpp

## Members

### Private

| Member         | Type             | Description                                          |
| -------------- | ---------------- | ---------------------------------------------------- |
| game_screen    | sf::RenderWindow | The window of the application.                       |
| game_width     | int              | The width of the game window.                        |
| game_height    | int              | The height of the game window.                       |
| clock_handler  | ClockHandler     | The clock of the game.                               |
| game_frequency | TimeHandler      | The timehandler to define the framerate of the game. |
| scene_manager  | SceneManager     | The scene manager to delegate actions for the scene. |

## Methods

### Public

| Method          | Parameters                                                                      | Special keywords | Return type | Description                                                                                                                                                                 |
| --------------- | ------------------------------------------------------------------------------- | ---------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Game            | int game_width, int game_height, std::string game_title, float framerate = 60.f | **None**         | Constructor | Constructor. Requires the width and height of the game window and its title too.                                                                                            |
| game_start      | Scene\* first_scene, bool vsync = true                                          | **None**         | void        | Start the game. This begins the game cycle, verifying if the window is still open to do the operations. It requires the first scene to be played and the bool to use vsync. |
| get_game_width  | **None**                                                                        | const            | int         | Getter for the game width                                                                                                                                                   |
| get_game_height | **None**                                                                        | const            | int         | Getter for the game height.                                                                                                                                                 |

### Private

| Method              | Parameters | Return type | Description                                                                                                                           |
| ------------------- | ---------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| handle_time_actions | **None**   | void        | This will handle the actions inside the framerate.                                                                                    |
| process_events      | **None**   | void        | This will process the events.                                                                                                         |
| clear_and_draw      | **None**   | void        | This will clear the screen, draw and display the entities of the current scene. It calls for the draw_entities method from the scene. |