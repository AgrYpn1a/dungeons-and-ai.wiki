# `NetworkGameServer.java`

NetworkGameServer is a remote object (a feature from `java.rmi`) and is using a mechanism called "remote method invocation" to create a communication channel between clients and the server.

```java
public final class NetworkGameServer extends UnicastRemoteObject implements INetworkGameServer { ... }
```

All the remote actions that client may invoke are specified in the interface `INetworkGameServer`:

```java
    public void registerClient(INetworkGameClient client) throws RemoteException;

    public boolean isServer() throws RemoteException;

    public boolean isMyTurn(UUID id) throws RemoteException;

    public Queue<Vector2> requestPath(UUID playerId, Vector2 target) throws RemoteException;

    public EPlayerActionResult doAction(UUID playerId, Vector2 target) throws RemoteException;

    public void endTurn(UUID playerId) throws RemoteException;
```

There are also few of the server-side only methods, defined in the server class only - not to be invoked remotely. As already mentioned, the core gameplay logic is executed on the server and so all possible user actions are defined in the current class. For example, the most complex one, user action:

```java
    public EPlayerActionResult doAction(UUID playerId, Vector2 target) throws RemoteException {
		/** Not current players turn */
		if(!currentPlayer.equals(playerId)) {
			return EPlayerActionResult.Failed;
		}

		Optional<NetworkPawn> pawn = netPawns.stream().filter(p -> p.getOwnerId().equals(playerId)).findFirst();
		NetworkPawn netPawn = pawn.get();

		/** Find path */
		Queue<Vector2> path = requestPath(playerId, target);

		if(path == null || (path != null && path.size() == 0)) {
			return EPlayerActionResult.Failed;
		}

		/**
		 *
		 * We're observing target element and calculating possible actions
		 * 1. Move
		 * 2. Loot
		 * 3. Attack
		 *
		 **/
		Entity targetEntity = World.getInstance().getEntityAtPoint(target);
		PlayerPawn playerPawn = (PlayerPawn) netPawn.getPossessedPawn();

		/** Movement */
		if(targetEntity == null) {
			int pathCost = World.getInstance().getPathCost(path);

			if(playerPawn.consumeActionPoints(pathCost)) {
				// Notify of action points consumed
				for(Map.Entry<UUID, INetworkGameClient> entry : clients.entrySet()) {
					INetworkGameClient client = entry.getValue();
					client.onPlayerPawnActionPointsChange(netPawn.getId(), pathCost);
				}

				netPawn.getPossessedPawn().move(path);
				return EPlayerActionResult.Success;
			}
		} else {
			Pawn targetPawn = (Pawn) targetEntity;

			/** Attack */
			if(targetPawn != null) {
				// Attack without movement
				int attackCost = 2;
				if(path.size() == 1 && playerPawn.consumeActionPoints(attackCost)) {
					// Notify of action points consumed
					for(Map.Entry<UUID, INetworkGameClient> entry : clients.entrySet()) {
						INetworkGameClient client = entry.getValue();
						client.onPlayerPawnActionPointsChange(netPawn.getId(), attackCost);
					}

					netPawn.getPossessedPawn().move(path);
					return EPlayerActionResult.Success;
				} else {
					// TODO: Move first then attack
				}
			}
		}

		return EPlayerActionResult.NotEnoughActionPoints;
	}
```
This class will synchronise gameplay elements like player's action points, and the pawns are self synced through [[`NetworkPawn.java`]].

Another interesting point is spawning of players:

```java
	public void spawnPawn(NetworkPawn netPawn, Vector2 location, UUID playerId, boolean isPlayer) {
		logger.info("Called spawnPawn");

		if(isPlayer) {
            PlayerPawn pawnPlayer = new PlayerPawn(new PawnData(), location, false);
			pawnPlayer.setShouldRender(false);

			World.getInstance().spawn(pawnPlayer, location);

			netPawn.possessPawn(pawnPlayer);
			netPawns.add(netPawn);

			try {
				for(Map.Entry<UUID, INetworkGameClient> entry : clients.entrySet()) {
					INetworkGameClient client = entry.getValue();
					client.onSpawnPawn(netPawn.getId(), location, playerId, isPlayer);
				}

				// Initialise action points for first player
				if(playerId.equals(currentPlayer)) {
					pawnPlayer.consumeActionPoints(-Config.POINTS_PER_TURN);

					for(Map.Entry<UUID, INetworkGameClient> entry : clients.entrySet()) {
						INetworkGameClient currClient = entry.getValue();
						// Sending negative points will increment them instead
						currClient.onPlayerPawnActionPointsChange(netPawn.getId(), -Config.POINTS_PER_TURN);
					}
				}
			} catch(Exception e) {}
		}
	}
```
And synchronising pawn states, for example:

```java
    public void updatePawnPosition(UUID netPawnId, Vector2 newPosition) throws RemoteException {
		try {
			for(Map.Entry<UUID, INetworkGameClient> entry : clients.entrySet()) {
				INetworkGameClient client = entry.getValue();
				client.onPawnPositionChange(netPawnId, newPosition);
			}
		} catch(Exception e) {
			logger.error("[updatePawnPosition] " + e.getMessage());
		}
	}
```

For further reference on
```java
  client.onPawnPositionChange(netPawnId, newPosition);
```
see the [`NetworkGameClient.java`](NetworkGameClient.java).