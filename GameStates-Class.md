grid - ArrayList\<ArrayList\<Character\>\> containing the grid 
> Access this with the function getGrid

GamesState construction - accepts no arguments, set grid size to 10x10 and created a grid with no seeding, call seedMines(number of mines) to seed

getGrid - no arguments, returns grid as a ArrayList\<ArrayList\<Character\>\>

setGridCord - sets a cordinate of the grid to specified value; accepts int x, int y, and the character to set the tile to
> currently, i am settings x as an unmarked mine, y as a tile marked that doesnt have a mine, # as a non mine tile, and X as a marked mine

countAdjMines - returns how many mines are adjecent to specified mines, accepts int x, int y
> returns int

isMine- checks if a given square is a mines; accepts int x, int y
> retunrs boolean, half of this was written by chat gpt so it may be bugged but i think its good

isVictory - no args, is the grid in the victory state
> returns boolean

seedMines - adds mines to the grid, accepts one argument num which is the number of desired mines