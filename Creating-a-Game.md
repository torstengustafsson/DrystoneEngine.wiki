# Creating a Game

Currently, a game can be created simply by including the main class defined in "GameEngine.h", creating an instance of it

    #include "GameEngine.h"

    int main(int argc, char *argv[]) {
      Game theGame(fps);

      while (!Globals::quit) {
        // run the game
        theGame.frame();
      }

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

Then you can bind your custom commands to SDL input, like this:

    std::shared_ptr<InputHandler> inputHandler = theGame.inputHandler();
    inputHandler->addInputMapping(SDLK_x, new MyCommand());
