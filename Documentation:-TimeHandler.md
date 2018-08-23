## Type

Concrete class

## Description

A **TimeHandler** is a class that helps you on dealing with
timed operations. It works with **ClockHandler** and
**Scene**. In normal scenes, you just have to use the
constructor to instance a **TimeHandler** at the
*start()* method of the scene and the *time_to_update()*
method to check if the time has passed, in *update()*.

## Include

gs2d_engine/concrete/time_handler.hpp

## Data members

### Private

| Member | Type | Description |
| ------ | ---- | ----------- |
| last_update | sf::Time | The time since the last update. |
| update_rate | sf::Time | The framerate, in seconds. |

## Member functions

### Public

| Method | Parameters | Special keywords | Return type | Description |
| ------ | ---------- | ---------------- | ----------- | ----------- |
| TimeHandler | **None** | **None** | Constructor | Constructor. |
| TimeHandler | sf::Time update_rate | **None** | Constructor | Constructor. Sets the update rate. |
| restart | sf::Time elapsed_time | **None** | void | Restart the time handler with the elapsed_time. The elapsed time is known by the ClockHandler, and it is recommended that the time handler restarts any time handler(by clockhandler.restart_time_handler(TimeHandler*)). |
| reset_last_update | **None** | **None** | void | Update the last update to the restart of the clock. |
| set_update_rate | sf::Time update_rate | **None** | void | Setter for update_rate. |
| time_to_update | **None** | **None** | bool | Returns true if it's time to update something. False otherwise. By update, it's meant the time space of update_rate after the last_update. |