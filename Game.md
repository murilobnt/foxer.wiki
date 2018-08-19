## Type

Concrete class

## Description

A **Game**'s object is responsible for maintaining
the game cycle. It uses **SceneManager**, which
calls **Scene** functions.

## Include

gs2d_engine/concrete/game.hpp

## Members

    private:
    sf::RenderWindow game_screen;
    int game_width;
    int game_height;

    ClockHandler clock_handler;
    TimeHandler game_frequency;

    SceneManager scene_manager;

## Methods

    private:
    void handle_time_actions();
    void process_events();
    void clear_and_draw();

    public:
    Game(int game_width, int game_height, std::string game_title, float framerate = 60.f);
    void game_start(Scene* first_scene, bool vsync = true);
    int get_game_width() const;
    int get_game_height() const;