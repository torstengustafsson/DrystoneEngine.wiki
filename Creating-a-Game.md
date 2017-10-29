# Creating a Game

Currently, a game can be created simply by including the main class defined in "GameEngine.h", creating an instance of it

    #include "GameEngine.h"

    int main(int argc, char *argv[]) {
      GameEngine theGame(60); // tell it to render at 60 frames per second
      theGame.run();

      return 0;
    }

# Input
To add input to the game, you create commands which implement the InputCommand interface.
ex:

    #include "input/inc/InputCommand.h"
    class MyCommand : public Input Command {
    public:
      MyCommand(); // initialize stuff
      void execute() override; // do stuff
    }

---

Then you can bind your custom commands to SDL input, like this:

    std::shared_ptr<InputHandler> inputHandler = std::make_shared<InputHandler>();
    inputHandler->addInputMapping(SDLK_x, new MyCommand());

---

The GameEngine want control over the input handler, so you will have to pass it to the GameEngine on initialization, like this:

    std::shared_ptr<InputHandler> inputHandler = std::make_shared<InputHandler>();
    inputHandler->addInputMapping(SDLK_x, new MyCommand()); // run MyCommand when user presses x
    GameEngine theGame(inputHandler, 60);

---

Or, alternatively, you can create a GameEngine and then get access to a pointer to its InputHander, like this:

    GameEngine theGame(60);
    std::shared_ptr<InputHandler> inputHandler = theGame.inputHandler();
    inputHandler->addInputMapping(SDLK_x, new MyCommand());

---

It is also possible to bind one command to multiple input, like this:

    std::shared_ptr<MyCommand> command = std::make_shared<MyCommand>();
    inputHandler->addInputMapping(SDLK_a, command);
    inputHandler->addInputMapping(SDLK_b, command);
    inputHandler->addInputMapping(SDLK_c, command);
