## Type

Concrete class

## Description

An **App**'s object is responsible for maintaining
the application's run cycle. It uses **SceneProxy**, which
calls **Scene** functions.

## Include

gs2d_engine/app_cycle/app.hpp

## Members

### Private

| Member        | Type             | Description                                                 |
| ------------- | ---------------- | ----------------------------------------------------------- |
| app_screen    | sf::RenderWindow | The window of the application.                              |
| app_width     | int              | The width of the application window.                        |
| app_height    | int              | The height of the application window.                       |
| clock_handler | ClockHandler     | The clock of the application.                               |
| app_frequency | TimeHandler      | The timehandler to define the framerate of the application. |
| scene_manager | SceneManager     | The scene manager to delegate actions for the scene.        |

## Methods

### Public

| Method         | Parameters                                                                   | Special keywords | Return type | Description                                                                                                                                                                       |
| -------------- | ---------------------------------------------------------------------------- | ---------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| App            | int app_width, int app_height, std::string app_title, float framerate = 60.f | **None**         | Constructor | Constructor. Requires the width and height of the application window and its title too.                                                                                           |
| app_start      | Scene\* first_scene, bool vsync = true                                       | **None**         | void        | Start the app. This begins the application cycle, verifying if the window is still open to do the operations. It requires the first scene to be played and the bool to use vsync. |
| get_app_width  | **None**                                                                     | const            | int         | Getter for the application width                                                                                                                                                  |
| get_app_height | **None**                                                                     | const            | int         | Getter for the application height.                                                                                                                                                |

### Private

| Method              | Parameters | Return type | Description                                                                                                                           |
| ------------------- | ---------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| handle_time_actions | **None**   | void        | This will handle the actions inside the framerate.                                                                                    |
| process_events      | **None**   | void        | This will process the events.                                                                                                         |
| clear_and_draw      | **None**   | void        | This will clear the screen, draw and display the entities of the current scene. It calls for the draw_entities method from the scene. |
