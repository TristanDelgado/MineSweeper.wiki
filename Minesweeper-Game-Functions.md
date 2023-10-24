1. initializeGame()
Description: Initializes the game board with empty cells, mine board, and revealed cells.
Usage: Called at the start of a new game.
Example:
MinesweeperGame game = new MinesweeperGame();
game.initializeGame();

2. placeMines()
Description: Randomly places mines on the mine board.
Usage: Called during game initialization.
Example:
game.placeMines();

3. fillNumbers()
Description: Fills in numbers on the mine board, indicating the number of adjacent mines.
Usage: Called during game initialization.
Example:
game.fillNumbers();

4. incrementNeighbors(int row, int col)
Description: Increments the neighbor cells' count for a given mine cell.
Usage: Called when a mine is placed on the mine board.
Example:
game.incrementNeighbors(row, col);

5. displayGameBoard()
Description: Displays the game board, showing revealed and unrevealed cells.
Usage: Called during the game to visualize the current state.
Example:
game.displayGameBoard();

6. isGameOver()
Description: Checks if the game is over (either the player hit a mine or all non-mine cells are revealed).
Usage: Called during the game loop to determine the game's status.
Example:
if (game.isGameOver()) {
    // Game over handling
}

7. playGame()
Description: Implements the game loop, allowing the player to interact with the game.
Usage: Called to start and play the game.
Example:
game.playGame();

8. revealEmptyCells(int row, int col)
Description: Recursively reveals empty cells and their neighbors.
Usage: Called when the player selects an empty cell.
Example:
game.revealEmptyCells(row, col);
