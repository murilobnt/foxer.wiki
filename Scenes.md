# Scene

## Type

Abstract class

## Description

A **Scene** represents a state of your application, and
it's used on **Game**, through **SceneManager**, to
be executed.

## Include

gs2d_engine/abstract/scene.hpp

## Members

    private:
    SceneManager *scene_manager;

    protected:
    std::vector<TimeHandler*> time_handlers;

## Methods

    virtual ~Scene();
    virtual void start() = 0;
    virtual void update() = 0;
    virtual void handle_event(sf::Event event, sf::RenderWindow &screen) = 0;
    virtual void draw_entities(sf::RenderWindow &window) = 0;
    virtual void reset_time_handlers(ClockHandler &clock_handler);
    virtual void on_exit();
    void change_scene(Scene *next_scene);
    void set_scene_manager(SceneManager *scene_manager);
    SceneManager *get_scene_manager();