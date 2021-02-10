# Overview
The pure ELO matchmaker is a direct implementation of an ELO matchmaking system with no bells or whistles, designed for when you just need a matchmaker for your 1v1 game with no additional bloat.

## Implementation
Download the MMLib-x.y.zR/J.jar file from this repository

Add it the same way you would add any other Java Library

## Useage
To start, create a new PureELOMatchmaker object. This contains all the methods needed to utilise the functionality, and is in the package com.seabrookte.MMLib.Matchmakers.

PureELOMatchmaker has one constructor (debugOutputMode) which can be set. If none is provided, this is set to false.

While debugOutputMode is true, the matchmaker program will output all operations to Java's default console. Leave this as false if you find it slowing down your program.

### Getters/Setters

 There are getters and setters for the following parameters:

`int kFactor (getKFactor/setKFactor):`
*kFactor* is the maximum allowed change in ELO for a single match

`SimplePlayer player (getPlayer(int index)):`
This method returns the player with the given ID to allow for access to the elements. Will return a blank player of name "ERROR" if one does not exist


### Adding a new Player

By using the addPlayer method, the system will create and store a new SimplePlayer. It takes a string (playerName) as an argument, and can be given an int (startingELO) as a second argument. If no starting ELO is provided, the player is created with starting ELO 1500. This method will return the player's unique matchmaker ID, so be sure to store this.

### Forming matches
The addPlayerToQueue and removePlayerFromQueue methods do exactly what you'd expect. They take an integer (playerID) as an argument, representing the matchmaker ID of the player. Both functions will return true if successfuly completed, and false if they do not complete.

addPlayerToQueue will, if the player exists, add them to the matchmaking queue.

removePlayerFromQueue will, if the player is in queue, remove them from queue.


While a player is in queue, it means they are eligable to join a game. By calling the formMatch method, the system will attempt to create a match between the first two players it can find with an ELO difference equal to or less than the maximum ELO provided. If it can find a valid pair, it will return an array containing the IDs of the two players. If it cannot produce a valid game, it will return -1.

Once the match is concluded, call the registerMatch method to calculate the results of the match. It takes two integers as IDs for the arguments, with the first one provided being the winner of the match. It will recalculate the player's ELOs and adjust them appropriatley.


### Minimum/Maximum ELO
The SimplePlayer class contains methods for setting a minimum and maximum ELO. By default, a player has a minimum ELO of 0 and no maximum. To change this, access the player with getPlayer and use setProcessMode to change this. The three possible variants are as follows:

> REJECT: The system will reject all operations that would take the ELO above the maximum or below the minimum
> FORCE: The system will process all operations with no regard for the max or min
> CUTOFF: The system will, when asked to change the ELO to above the maximum, set it to the minimum, and the same for the minimum. This is the default.
