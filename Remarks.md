## Heuristics
* No lambdas -> the solution is "A".

## State-tree searching approach
The only way to solve all of the maps (especially these with flooding and future additions) seems to be traversal of game-tree. Nodes are states of the game, edge between A and B means you can transform A to B with executing one command. 

Such tree will obviously grow very quickly so it's important to use optimizations:
* [A* algorithm](http://en.wikipedia.org/wiki/A*_search_algorithm) would be much better than traditional BFS, number of lambdas-collected-so-far would be a candidate for a good distance function.
* Something similar to [Transposition table](http://en.wikipedia.org/wiki/Transposition_table) would be needed to avoid processing duplicated nodes. The game is very prone to generating many identical states using different paths. 
* We should remember best solution found so far to be able to return it immediately after receiving SIGINT signal
* It's not necessary to keep whole tree in memory all the time, generating the next nodes dynamically and forgetting the ones we don't need would save a lot of memory.
* Previous point kind of contradicts detecting duplicates
* Other heuristics?

