# `GameMatch.java`

Class that will process the current game match.

As soon as the game match is created, it will contact the clients and let them know that the game is ready using socket stream communication. Here we will also make sure to initialise the remote registry in order to support gameplay logic via RMI.

```java
    private void startMatch() throws RemoteException {
        MatchPlayer p1 = players.get(0);
        MatchPlayer p2 = players.get(1);

        /** Initialize network stuff */
        registry = LocateRegistry.createRegistry(16000);

        netGameServer = (NetworkGameServer) NetworkGameServer.getInstance();
        registry.rebind(NetworkGameServer.class.getSimpleName(), netGameServer);

        try {
            // Notify both players of connection
            p1.out.writeByte(EDAIProtocol.Connected.value);
            p1.out.flush();

            p2.out.writeByte(EDAIProtocol.Connected.value);
            p2.out.flush();
        } catch(Exception e) { logger.error(e.getMessage()); }

        state = EGameState.InProgress;
    }
```

On the other side of the "pipe" the `DAIGameClient.java` will react and to messages:

```java
    private void handleMessage(NetworkData nData) {
        EDAIProtocol message = nData.type;
        logger.info("[handleMessage] -> Got " + message);

        /** This should be the first message coming from the server */
        if(message == EDAIProtocol.Connected) {
            try {
                netGameServer = NetworkGameServer.getInstance();
                netGameClient = NetworkGameClient.getInstance();

                netGameServer.registerClient(netGameClient);

                PlayerController.getInstance().initNetworking(netGameServer);
            } catch(Exception e) {
                logger.error(e.getMessage());
            }
        }
    }
```

which are received in a helper class, that will run in its own thread `NetworkListener.java`:

```java
    @Override
    public void run() {
        while(!Thread.currentThread().isInterrupted()) {
            try {
                // Let the server know, client is alive
                out.writeObject("OK");

                EDAIProtocol type = EDAIProtocol.fromByte(in.readByte());

                switch(type) {
                    case Connected: {
                        NetworkData nData = new NetworkData();
                        nData.type = type;
                        messageQueue.offer(nData);
                        break;
                    }

                    default: {
                        continue;
                    }
                }
            } catch(Exception e) { }
        }
    }
```

The communication is done via a "message queue" which is a `ConcurrentLinkedQueue<>();` in order to ensure proper thread communication.
