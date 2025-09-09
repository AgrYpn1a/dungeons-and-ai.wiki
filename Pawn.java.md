# `Pawn.java`
This is a core class that represents a pawn in the world. this is intended to be used for player pawns and can be easily adjusted to be possessed by an enemy NPC.

Core logic is found here:
```java
    @Override
    public void tick(float deltaTime) {
        /** Process actions */
        // boolean hasAuthority = NetworkManager.isServer() || NetworkManager.isOffline();
        boolean hasAuthority = NetworkManager.isOffline();
        if(hasAuthority && path != null && !path.isEmpty()) {
            if(actionTick >= moveTime) {

                // Execute action
                actionTick = 0f;
                Vector2 targetPos = path.poll();

                /** -> Attack */
                Entity targetEntity = World.getInstance().getEntityAtPoint(targetPos);
                Pawn targetPawn = (Pawn) targetEntity;
                if(targetPawn != null) {
                    // TODO: Maybe calculate damage in a different way
                   int damage = 1 + (int)(Math.random() * 5);
                   targetPawn.doDamage(damage);
                   state = EPawnState.Ready;

                   return;
                }

                /** -> TODO: Loot */

                /** -> Move */
                setPosition(targetPos);

                /** Notify of changes */
                if(onPositionChanged != null) {
                    onPositionChanged.accept(targetPos);
                }

                /** End action processing */
                if(path.isEmpty()) {
                    state = EPawnState.Ready;
                }
            }
        }

        actionTick += deltaTime;
    }
```

It's important to note that the core pawn logic will run on server, clients are agnostic of it. A [`NetworkPawn`](NetworkPawn.java) will possess a regular pawn listen on the events (on server) and invoke required methods in order to synchronise the pawn's position and stats.

From here, we have a mechanism to implement any kind of action, so it is now trivial to add loot (pick-up action) or something else.