Welcome to the dungeons-and-ai wiki!

# About the project
Dungeons and AI is a demonstrative project built for the purpose of covering topics from two university courses:

- Objet oriented programming II
- Artificial Inteligence

the networking (distributed programming) and search algorithms.

## Technology overview
The project is based on [libGDX](https://libgdx.com/features/) framework but uses only a very limited set of its libraries - those that help us get things spinning fast and yet do not obscure the demonstrative purpose of this project. Of course, in a real world scenario of building a video game we would rely heavily on proven networking implementation and search algorithms provided by a known and trusted source, but in our case we decided to borrow only rendering and input libs from libGDX framework.

## Networking
Networking in this project is structured in what we thought would be the best way to illustrate two key concepts that Java offers:
 - Direct socket communication
 - RMI - Remote Method Invocation

That being said, we have two distinct pieces of network code:
1) Connecting players and matchmaking
This part is implemented using socket communications. A dedicated server will run and listen for incoming connections and accept them as clients. When enough clients have been connected it will automatically connect them in a match. From here and on, the logic is implemented using RMI.

2) Gameplay
Once the players are connected `GameMatch.java` takes over and creates an instance of `NewtorkedGameServer` class which then connects and communicates with instances of `NetworkedGameClient` class. More detailed explanation is found in networking chapters of the documentation.

## Pathfinding (search algorithms)
In order to demonstrate a search algorithm, or, in our case, a more appropriate name would be pathfinding algorithm we implemented A* that works in our world consisting that is represented by an NxN grid. Each player has only a limited number of actions points that are spent when moving or attacking, thus, player can move only a limited amount of tiles each turn. The algorithm will find a shortest path for the player, ignoring different tile costs, but avoiding obstacles. The algorithm is intentionally made "dumb" and will compute path not taking into account the cost of movement over different types of tiles. This is to make game more interesting.

# Gameplay


# Final words
