# `NetworkGameClient.java`

Another remote object that is initially defined on the clients and then registered on the server. The server will use it to communicate the updates back to the client. This enables our two-way communication between the server and the clients.

```java

public interface INetworkGameClient extends Remote {

    public UUID getId() throws RemoteException;

    public void onGenerateWorld(TileData[][] data) throws RemoteException;

    public void onSpawnPawn(UUID netPawnId, Vector2 location, UUID playerId, boolean isPlayer) throws RemoteException;

    public void onPawnPositionChange(UUID netPawnId, Vector2 position) throws RemoteException;

    public void onPawnStateChange(UUID netPawnId, EPawnState state) throws RemoteException;

    public void onPawnDataChange(UUID netPawnId, PawnData state) throws RemoteException;

    public void onPlayerPawnActionPointsChange(UUID netPawnId, int deltaPoints) throws RemoteException;
}

```

An interesting point to compare against [`NetworkGameServer.java`]() is player spawning logic. In this case, we just blindly listen and execute what the server has ordered us. Do note, that the `spawnPawn` is just a helper method and the spawning logic actually happens in `registerClient` method.

```java
    @Override
    public void onSpawnPawn(UUID netPawnId, Vector2 location, UUID playerId, boolean isPlayer) throws RemoteException {
        logger.info("[id:" + id + "] " + "onSpawnPawn called with netPawnId: " + netPawnId + ", playerId " + playerId);

        if(isPlayer) {
            NetworkPawn netPawn = new NetworkPawn(netPawnId);
            netPawns.add(netPawn);

            // Initialise player
            if(playerId.equals(id)) {
                PlayerPawn pawnPlayer = new PlayerPawn(new PawnData(), location, false);
                World.getInstance().spawn(pawnPlayer, location);

                // Make sure network pawn is controlling pawn
                netPawn.possessPawn(pawnPlayer);
                netPawn.setOwnerId(playerId);
                PlayerController.getInstance().setPlayerPawn(pawnPlayer);
                UIManager.getInstance().setPlayerPawn(pawnPlayer);
            } else {
                // Initialise opponent
                PlayerPawn pawnPlayer = new PlayerPawn(new PawnData(), location, true);
                World.getInstance().spawn(pawnPlayer, location);

                // Make sure network pawn is controlling pawn
                netPawn.possessPawn(pawnPlayer);
                netPawn.setOwnerId(playerId);
                PlayerController.getInstance().setOpponentPawn(pawnPlayer);
                UIManager.getInstance().setOpponentPawn(pawnPlayer);
            }
        } else {
            // TODO: Spawn NPC pawn
        }
    }
```