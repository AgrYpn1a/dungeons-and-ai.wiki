# `NetworkPawn.java`
Class is responsible for identifying correct pawn over the network. It also "possesses" a regular pawn and observes its state changes (happening on the server) in order to synchronise it properly.

```java
    private void handlePositionChanged(Vector2 newPosition) {
        try {
            INetworkGameServer server = NetworkGameServer.getInstance();
            if(server.isServer()) {
                ((NetworkGameServer)server).updatePawnPosition(this.id, newPosition);
            }
        } catch(Exception e) { /* TODO: Handle gracefully */}
    }
```