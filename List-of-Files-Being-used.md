DeploymentController.cs
* The deployment controller controls the players actions during the deployment phase

DiscoveryController.cs
* Handles input during the discovery phase of the game.

EndingGameController.cs
* The EndingGameController is responsible for managing the interactions at the end of a game.

GameController.cs
* The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

GameLogic.cs
* Loads a new graphics window, loads resources and runs game loop

GameResources.cs
* Stores all of the games media resources such as the images and audio

GameState.cs
* The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

HighScoreController.cs
* Controlls displaying and collecting high score data, the data is then saved to a file

MenuController.cs
* The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

UtilityFunctions.cs
* This includes a number of utility methods for drawing and interacting with the Mouse.

AiHArdPlayer.cs
* AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.

AiMediumPLayer.cs
* The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

AiOption.cs
* The different AI levels

AiPlayer.cs
* The AIPlayer is a type of player. It can readonly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

AttackResult.cs
* AttackResult gives the result after a shot has been made

BattleShipsGame.cs
* The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

Direction.cs
* The direction the ship can be oriented

ISeaGrid.cs
* The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

Player.cs
* Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

ResultOfAttack.cs
* The result of an attack

SeasGrid.cs
* The SeaGrid is the grid upon which the ships are deployed. The grid is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.

SeaGridAdapter.cs
* The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

Ship.cs
* A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
* Deployment information is supplied to allow ships to be drawn

ShipName.cs
* The names of all the ships in the game

Title.cs
* Tile knows its location on the grid, if its a ship and if it has been show before

TitleView.cs
* An enumeration that makes the titles visible