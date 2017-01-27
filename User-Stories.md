Edit this page and add some user stories so we can start dividing up the tasks.

As a user I want to be able to place my ships wherever I want so that I have freedom within the game.
- Conversation: If the ship is vertical it will start from the top. If the ship is horizontal it will start from the left. Ships cannot be placed outside of the board. Ships cannot intersect. You can only one of each type of ship per game. You must place all ships. Ships are reset after game is over.
- Confirmation: Test manual ship placement by the user placing all of the ships and having the board update in the view with the correct ship locations. 

As a user I want the game to end and to be able to start a new game so that I can play again.

As a developer I want to be able to send data from the back end model to the front end so that I can apply the game logic to the front end.

As a user I want to be able to fire at my opponent so that I can do something during the game.
- Conversation: can only fire one shot per tile. Model responds hit or miss. Model responds with notification if a ship is sunk. Can only fire once per turn. The boards are independent for each player.
- Confirmation: Run a unit test to shoot at an empty space and to sink a ship on the static testing board. check expected results for success.

As a user I want an AI so that I have something to play against.
- Conversation: Initial AI will solely operate off random number generator. Check if it has already fired there and fire somewhere else if true. Place ships randomly. 
- Confirmation: Turns are properly cycled and the view is updated by the AI's move.