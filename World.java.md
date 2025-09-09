# `World.java`
This is a core class that manages the world. generates tiles, converts coordinates and similar. We will describe only a few interesting points. 

The following code generates a world, it relies on simple random number generator to spawn a few obstacles and utilises power of [A*]() pathfinding algorithm go add some moss on the terrain to make it more interesting:
```java
    public void generateWorld() {
        tiles = new Tile[WORLD_SIZE][WORLD_SIZE];

        for(int y=0; y<WORLD_SIZE; y++) {
            for(int x=0; x<WORLD_SIZE; x++) {
                Tile tile = new Tile(
                    TextureManager.getInstance().getGroundTile(),
                    new Vector2(x, y)
                );
                tiles[y][x] = tile;
            }
        }

        /** Generate moss paths */
        ISearch search = new AStar(tiles);
        Queue<Vector2> mossPathA = search.findPath(tiles[1][1], tiles[12][8]);
        for(Vector2 pos : mossPathA) {
            tiles[(int) pos.y][(int) pos.x].setType(TileType.Moss);
        }

        Queue<Vector2> mossPathB = search.findPath(tiles[1][12], tiles[12][3]);
        for(Vector2 pos : mossPathB) {
            tiles[(int) pos.y][(int) pos.x].setType(TileType.Moss);
        }

        /** Generate holes and rocks */
        // TODO: Move this into its own config ?
        final int maxHoles = 12;
        final int maxRocks = 6;

        int holesCount = 12;
        int rockCount = 6;

        for(int y=0; y<WORLD_SIZE; y++) {
            for(int x=0; x<WORLD_SIZE; x++) {
                Tile tile = tiles[y][x];

                // Make sure we do not generate near the edges
                if(x > 3 && y > 3) {
                    // float mossFactor = (float) mossCount / maxMossTiles;
                    float holeFactor = (float) holesCount / maxHoles;
                    float rockFactor = (float) rockCount / maxRocks;

                    float random = (float) Math.random();

                    if(holeFactor >= rockFactor) {
                        if(holeFactor > random) {
                            tile.setType(TileType.Hole);
                            holesCount--;
                        }
                    } else if(rockFactor >= holeFactor) {
                        if(rockFactor > random) {
                            tile.setType(TileType.Rock);
                            rockCount--;
                        }
                    }
                }
            }
        }

        isInit = true;
    }
```

A path cost calculator used to determine how much of the desired path user may travel:
```java
    public int getPathCost(Queue<Vector2> path) {
        int cost = 0;

        for(Vector2 pos : path) {
            Tile t = getTileAtPoint(pos);
            int currCost = 1 * t.getCostModifier();
            cost += currCost;
        }

        return cost;
    }
```