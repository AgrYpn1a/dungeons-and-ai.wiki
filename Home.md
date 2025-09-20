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
The project as it is does not have many gameplay elements, the game is kept very simple at its core. However, with a little bit of cleanup and refactor we could have a solid basis, or I dare to say, an engine that should be able to support many different additions to the gameplay. 

In theory, we should be able to easily sync any gameplay / player information over the current networking system as well as add an NPC player that has its own turn, perhaps build a simple behaviour tree and give it a brain. 

The following video is an overview of what we have so far:
- https://www.youtube.com/watch?v=5Vwz1Q-SAQg&ab_channel=AgrYpn1a

Here are couple of screenshots from the battle:

![telegram-cloud-photo-size-4-5893511934563698718-y](https://github.com/user-attachments/assets/88e93e8a-1aee-47ac-8791-f8d86388cf60)
![telegram-cloud-photo-size-4-5900262583770926104-y](https://github.com/user-attachments/assets/86f2de59-8840-4584-9f5e-93dc6d5c0dbc)

## How does gameplay actually work
In this limited and demonstrative version of the game, we have the following gameplay "algorithm":

- Players will connect to the server and server will chose a player that first connected as the first player
- Gameplay is divided into turns, each player plays his own turn and when he has spent all action points or for whatever reason wants to end turn early
- Next player takes over and plays his turn
- The game ends once a player has killed another player

### How to move?
When it is your turn you may select an unoccupied field on the terrain. The game will compute shortest path to your target and you have to click once more on the target tile to confirm the action. If possible, the player will start moving towards the target and action points will be spent.

### How to end turn?
Once you're ready to end turn press `q`. You may or may not spend all action points before ending turn.

### How to attack?
In order to engage in combat, you need to be positioned next to your opponent. An attack will cost you 2 action points and you would attack in a same way as you would order a player to move to a target field.

# Conclusion
The code and its organisation is far from perfect, but we tried to keep some standards. There is currently an open PR that will contain further changes, cleanup and refactoring. This project may serve as a basis to build a small engine from that will work well for turn based games that use grid based terrain. 

There are couple of changes worth implementing in order to improve networking. Currently each action or information that we want to sync needs to be implemented through both `NetworkGameServer` and `NetworkGameClient` classes, but we could make it so that we send messages over the network that, once parsed, are understood in a correct way and update what is necessary. This way, we could have abstract network entities that know how to sync themselves. 


