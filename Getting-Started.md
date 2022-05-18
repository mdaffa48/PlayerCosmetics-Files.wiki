# Setup & Installation
Installation of the **Player Cosmetics** plugin is pretty easy, you just need to drag & drop the plugin to your server plugins folder and start the server. Player Cosmetics doesn't have any required dependencies however there are some Soft Dependencies to maximize the experience using this plugin or to hook with others plugins.

> Player Cosmetics doesn't have any required dependencies

Soft Dependencies
- AuthMe
- PlaceholderAPI
- Citizens
- Oraxen
- ItemsAdder

# Features
This are a list of features that should be documented

## Colorable Cosmetics
### What are colorable cosmetics?
Colorable Cosmetics is a Player Cosmetics feature where you can choose what colors you want to be applied to the cosmetics. Want to see the feature in action? Check the video below!

[![Colorable Cosmetics Video Preview](http://img.youtube.com/vi/-L7ep8XuofQ/0.jpg)](http://www.youtube.com/watch?v=-L7ep8XuofQ)

## Wardrobe
### Features
List of features that exist in wardrobe.

- Configure the rotation speed of the model (NPC)
- Clear chat on wardrobe enter
- Disable player from sending a chat message while on wardrobe
- Disable player from receiving chat messages while on wardrobe
- Disable player from executing any commands while on wardrobe
- Configure the maximum time that the player can spend on wardrobe (put '0' to disable)
- Create as many boss bars as you want
- Send title bar on wardrobe enter and exit (mainly used to send a black screen animation)
- Play sounds on wardrobe enter and exit
- Send messages on specific events in the wardrobe
- Save the player's wardrobe session when the player leaves or the server restarts, which means the player will go straight back into the wardrobe If their session is unfinished.

### How to setup
To set up a wardrobe is quite simple and pretty straightforward, you just need 3 locations (enter location, exit location, model location), and here's the step-by-step tutorial.

1. Use command /cosmetics wardrobesetup to bring up the setup GUI.
2. There should be 3 buttons (items) to set the locations that will be used later.
3. Stand at a location you desired and click the button inside the setup GUI, and do the same for each location.
4. After all 3 buttons material turns into green wool, which means you have successfully set up the wardrobe system and you can send the player into the wardrobe by using /cosmetics wardrobe [player] command.
5. (Optional) Configure options, title bar, bossbars, sounds, and messages that will be used in wardrobe on wardrobe.yml file.

Check out the tutorial video below:

[![Wardrobe Setup Video Tutorial](http://img.youtube.com/vi/13_NjIFef9c/0.jpg)](http://www.youtube.com/watch?v=13_NjIFef9c)

### Default Config
The default config can be found [here](https://github.com/mdaffa48/PlayerCosmetics-Files/blob/main/wardrobe.yml)