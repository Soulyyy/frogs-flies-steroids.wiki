Welcome to the frogs-flies-steroids wiki!

To start the application, build with:

gradle fatJar

then run server-all-1.1.jar

to open up clients, run client-all-1.1.jar


The project uses RMI.

Only difference from the specification is the naming, this project assigns a name on startup as a command line argument.

For this implementation, starting the application automatically connects and takes the players name.

The player is handled as a spectator.

When the player clicks either frog or fly, only then is the player put into the game.