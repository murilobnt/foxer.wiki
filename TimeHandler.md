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

## Members

    private:
    sf::Time last_update;
    sf::Time update_rate;

## Methods

    public:
    TimeHandler();
    TimeHandler(sf::Time update_rate);

    void restart(sf::Time elapsed_time);
    void reset_last_update();

    void set_update_rate(sf::Time update_rate);
    bool time_to_update();