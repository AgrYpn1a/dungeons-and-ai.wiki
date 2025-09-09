# `DAIServer.java`

DAI server will run and open up a daemon thread that accepts socket connections:

```java
        /** Connection handler */
        connectionThread = new Thread() {
            @Override
            public void run() {
                try {
                    while(!Thread.currentThread().isInterrupted()) {
                        try {
                            Socket client = ss.accept();
                            playerClients.put(client);

                            logger.info("> Client connected: " + client.getInetAddress());
                        } catch(IOException e) {
                            // TODO: Maybe handle gracefully
                            e.printStackTrace();
                        }
                    }
                } catch(Exception e) {
                    System.out.println(e.getMessage());
                }
            }
        };

        connectionThread.start();
```

and then the main matchmaking logic will run and initialise the match when enough players have been connected:
```java
            while(!Thread.interrupted()) {
                Thread.sleep(2000);

                /** Try to pair players into a match */
                logger.trace("Number of players in lobby: " + playerClients.size());
                logger.trace("Number of active games: " + matches.size());

                /** Create match when we have two players. */
                if(playerClients.size() == 2) {
                    Socket c1 = playerClients.take();
                    Socket c2 = playerClients.take();

                    GameMatch match = new GameMatch(c1, c2);
                    match.start();

                    matches.add(match);
                }

                /** Clear ended games */
                int i = 0;
                while(i < matches.size() && !matches.isEmpty()) {
                    if(matches.get(i).getGameState() == EGameState.Ended) {
                        matches.remove(i);
                    }
                    i++;
                }
            }
```

`playerClients` is a blocking queue:

```java
    private BlockingQueue<Socket> playerClients;
```

a concurrent friendly structure used to communicate between main server's thread and a daemon thread that accepts connections. From now on, a match will be created and [`GameMatch.java`](GameMatch.java) will take over.