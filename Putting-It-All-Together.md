1. Game initializes each of the Controllers.
   1. BoardController is passed the GraphicsEngine, as it will be responsible for the board.
2. Game instructs BoardController to create a new Board.
   1. This creates a new Field()
3. Game instructs RoadController to create a starting road @ 0,0
   1. By default, this will be a Half-Right
   2. This creates the half-right road
   3. Game sends this to the BoardController as an Item
   4. BoardController places it on the Field.
3. Game instructs CacheTowerController to create a new Cache Tower
   1. This creates a new Cache Tower
   2. Game sends this to the BoardController as an Item
   3. BoardController places it on the Field.