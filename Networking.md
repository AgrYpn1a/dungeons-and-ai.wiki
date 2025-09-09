# Networking
This section of the documentation will cover pieces of code that deal with networking. 

## The client-server architecture
The game relies on an `authoritative` server to process core gameplay logic and update the clients. That is why a separate binary is created - the dedicated server. In order to run the game, a dedicated server must exist and must be reachable over the network. The clients will look for server and try to connect to it. Once two clients have connected, server will initiate the match. 

## The authoritative server
This kind of approach is popular with certain types of games where real time updates are not critical. For example, a real-time strategy game may use this approach, and process only the inputs that are sent by the clients. It will collect all inputs from all clients during a tick and notify every client of every input by another client. The clients will then run simulations of the inputs and the game will render expected world state. This approach, however, requires determinism on the clients. 

Our game relies on similar architecture, but due to no real-time requirements (it is turn-based) we decided to not worry much about optimisation in our case, so the server will respond back with the actual game state updates, instead of just inputs. The simulation is done on the server, and the clients are updated accordingly.
