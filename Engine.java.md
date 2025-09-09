# `Engine.java`
This is a core class that makes sure the game runs and renders properly. It manages entities, updates them on time and renders them in appropriate layer.

In order to properly instantiate new entity in the world we need to call 
```java 
    public synchronized void registerEntity(Layer layer, Entity entity) {
        layerEntities.get(layer).add(entity);
        tickables.add(entity);
    }
```
the method is `synchronized` since the entities may spawn on instructions given by server at any moment.

Engine defines specific rendering layers in order to be able to give priority to sprites when rendering them on top of each other:
```java
    private Layer[] layers = new Layer[] {
        Layer.Default,
        Layer.Player,
        Layer.Indicators,
        Layer.UI
    };
```

then it defines maps that keep track of [`Viewport`]() and entities in the corresponding layers:

```java
    private Map<Layer, Optional<Viewport>> layerViewports;
    private Map<Layer, ArrayList<Entity>> layerEntities;
```

Here is the heart of our engine:

```java
    public void render(float dt) {
        // Headless mode
        if(mainBatch == null) {
            return;
        }

        for(int i=0; i<layers.length; i++) {
            Layer layer = layers[i];
            Optional<Viewport> viewport = layerViewports.get(layer);
            List<Entity> entities = layerEntities.get(layer);

            if(viewport.get() != null && entities.size() > 0) {
                viewport.get().apply();
                mainBatch.setProjectionMatrix(viewport.get().getCamera().combined);

                for(int j=0; j<entities.size(); j++) {
                    if(entities.get(j).shouldRender()) {
                        entities.get(j).render(mainBatch, dt);
                    }
                }

                // We need to flush here, in order not to mix viewports
                mainBatch.flush();
            }
        }
    }

    public void tick(float dt) {
        for(ITickable t : tickables) { t.tick(dt); }
    }
```