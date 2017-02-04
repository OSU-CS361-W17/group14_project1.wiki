As a user I want to be able to place my ships wherever I want on the user’s board so that I have freedom within the game. (Rey Pocius)
- Conversation: If the ship is vertical it will start from the top. If the ship is horizontal it will start from the left. Ships cannot be placed outside of the board. Ships cannot intersect. You can only one of each type of ship per game. You must place all ships. Ships are reset after game is over.
- Confirmation: Test manual ship placement by the user placing all of the ships and having the board update in the view with the correct ship locations. 

As a user I want to be able to fire at my opponent so that I can advance the game. (Logan Miller)
- Conversation: can only fire one shot per tile. Model responds hit or miss. Model responds with notification if a ship is sunk. Can only fire once per turn. The boards are independent for each player.
- Confirmation: Run a unit test to shoot at an empty space and to sink a ship on the static testing board. check expected results for success.

As a user I want a primitive AI that will place its own ships so that I have ships to fire at.
Place ships randomly. (Julian Weisbord)
* Conversation: The AI will randomly place its ships within the boundaries of the game board. It will only place the 5 specific ships and will place them all in non-overlapping positions. 
* Confirmation: Run a test to see if all 5 ships were placed in an array after the AI places them. Add unit test to determine that non of the ships overlap coordinates based on ship length.

As a user, I would like a primitive AI that will be able to fire on my ships so that I have a possibility of losing or winning. (Justin Chang)

* Conversation: AI will solely operate off of a random number generator. Check if it has already fired in that space and fire somewhere else if true. Check if random number generator is operating within the range of the 10 by 10 board.

* Confirmation: Run a unit test to shoot at a ship on the main players board and attempt to sink it. Check expected results for success. Run a test to look through the array of past shots to see if the AI's shots are placed in the array.
