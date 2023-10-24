GameDriver Class
- Function is to start the game, initialize all of the scenes and detect when a new scene needs to be displayed.

TitleScene Class
- Contains and sets up the title scene

WinLoseScene Class
- Contains both the win and lose scenes. 
The "getWinScene" will return the win scene
The "getLoseScene" will return the lose scene

GameScene Class
- Initializes the game scene
- Will implement both the gamestate class and the MineObjects Class
- Once the game is completed the GameScene will send a signal to the GameDriver Class for a scene change
