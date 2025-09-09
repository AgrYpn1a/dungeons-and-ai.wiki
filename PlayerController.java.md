# `PlayerController.java`
Class that handles user's interaction with the game as well as certain gameplay parameters. A singleton pattern is used here:

```java
    private static PlayerController instance;
    public static PlayerController getInstance() {
        if(instance == null) {
            return new PlayerController();
        }

        return instance;
    }
```
to ensure single instance of the controller per game instance.

Here's how we will initialise the player controller and register relevant callbacks in order to be able to react on actual input:

```java
    public PlayerController() {
        input = new PlayerInput();

        input.registerInput(EInputAction.Main, this::processMainAction);
        input.registerInput(EInputAction.EndTurn, this::processEndTurn);

        actionIndicator = new Entity() {
            @Override
            public void registerEntity() {
                Engine.getInstance().registerEntity(Layer.Indicators, this);

                this.AddComponent(new RenderComponent(TextureManager.getInstance().getIndicator()));
                this.setPosition(new Vector2(1, 1));
            }

            @Override
            public void render(SpriteBatch batch, float deltaTime) {
                Optional<RenderComponent> r = this.getComponent(RenderComponent.id);
                if(r.get() != null) {
                    // Vector2 worldPos = World.toWorldPos(this.getTransform().getPosition());
                    batch.draw(
                        r.get().getTexture(),
                        this.getTransform().getPosition().x,
                        this.getTransform().getPosition().y
                    );
                }
            }
        };

        Engine.getInstance().registerTickable(this);
        Gdx.input.setInputProcessor(input);

        if(NetworkManager.isOffline()) {
            search = new AStar();
        }

        instance = this;
    }
```
Action indicator is our hover-over the world tile entity.

The most basic interaction with the world is hovering over the world tiles. This will render a marker over the targeted tile:

```java
    @Override
    public void tick(float deltaTime) {
        if(!World.getInstance().isInit()) {
            return;
        }

        // Networking not initialised yet and not in offline mode!
        if(!NetworkManager.isOffline() && networkGame == null) {
            return;
        }

        if(NetworkManager.isOffline() || !NetworkManager.isServer()) {
            Vector3 mouseInWorld = UIManager.getInstance().getMouseWorldPos();
            Tile tile = World.getInstance().getTileAtPoint(World.worldToGrid(mouseInWorld));

            // Render action indicator over an entity in the world
            if(tile != null) {
                actionIndicator.setPosition(World.toWorldPos(tile.getPosition()));
            }
        }
    }
```

Helper method that renders the path:

```java
    /** Renders current path */
    private void renderPath() {
        if(path == null) {
            return;
        }

        // Make sure we have enough markers
        while(cachedPathMarkers.size() < path.size()) {
            cachedPathMarkers.add(pathMarkerPool.borrowFrom());
        }

        // Clear old path
        for(Entity marker : cachedPathMarkers) {
            marker.setShouldRender(false);
        }

        int i = 0;
        int costSoFar = 0;
        for(Vector2 pos : path) {
            cachedPathMarkers.get(i).setPosition(pos);
            cachedPathMarkers.get(i).setShouldRender(true);
            cachedPathMarkers.get(i).changeType(EIndicator.PathMarker);

            // Calculate cost and update path markers
            ITraversable t = World.getInstance().getTraversableAtPoint(pos);
            costSoFar += 1 * t.getCostModifier();

            if(costSoFar > myPlayerPawn.getActionPoints()) {
                cachedPathMarkers.get(i).changeType(EIndicator.PathUnreachableMarker);
            }

            if(i == path.size() - 1) {
                cachedPathMarkers.get(i).changeType(EIndicator.PathTargetMarker);
            }

            i++;
        }
    }
```

In order to support basic offline mode, we have some of the server logic here as well, and in another case, we're requesting the path from the server remote object:

```java
    public void processMainAction(Vector3 screenMousePos) {
        if(!canDoAction()) {
            return;
        }

        Vector3 mouseInWorld = UIManager.getInstance().getMouseWorldPos();
        Entity e = World.getInstance().getTileAtPoint(World.worldToGrid(mouseInWorld));

        if(NetworkManager.isOffline()) {
            int playerX = (int) myPlayerPawn.getPosition().x;
            int playerY = (int) myPlayerPawn.getPosition().y;
            path = search.findPath(
                World.getInstance().getTiles()[playerY][playerX],
                World.getInstance().getTiles()[(int)e.getPosition().y][(int)e.getPosition().x]);

            renderPath();

            /** Confirm action */
            if(target != null && target.equals(e.getPosition())) {
                myPlayerPawn.move(path);
                target = null;
            } else {
                target = e.getPosition();
            }
        } else {
            try {
                path = networkGame.requestPath(NetworkGameClient.getInstance().getPlayerId(), e.getPosition());

                renderPath();

                /** Confirm action */
                if(target != null && target.equals(e.getPosition())) {
                    networkGame.doAction(NetworkGameClient.getInstance().getPlayerId(), target);
                    target = null;
                } else {
                    // Update target
                    target = e.getPosition();
                }
            } catch(Exception err) {
                logger.error("Error communicating with NetworkGame: " + err.getMessage());
            }
        }
    }
```