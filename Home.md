Welcome to the GameOfDeath wiki!

Your objective is to get to the exit designated with a yellow arrow.
With each player-bunny step the evil invaders will make their step. Their society lives according to [Convey's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life) rules as follows:
 - Any live cell with fewer than two live neighbours dies, as if caused by under-population.
 - Any live cell with two or three live neighbours lives on to the next generation.
 - Any live cell with more than three live neighbours dies, as if by overcrowding.
 - Any dead cell with exactly three live neighbours becomes a live cell, as if by reproduction.

When the invader stomps on the cell with the bunny (or the bunny is careless enough to move to the cell with the invader) the bunny dies (that's a horrifying death).

Only 2 levels available so far!

The web-player build archive is located [here](https://github.com/sichevoi/GameOfDeath/blob/master/web-player.zip). It should just run after unpacking (if there are no movement controls - try to re-run, the player glitches sometimes).

The x-code project is located in the [ios-release](https://github.com/sichevoi/GameOfDeath/tree/master/ios-release) folder, but it's missing the unity iphone library, which is too large to upload to github.

Graphics credits:
- Grid (invaders and the bunny) - [Mr. VibeCode](http://vibecode.me/)
- Movement control and reset buttons - [Rawdanitsu@opangameart](http://opengameart.org/content/new-blue-gui)
