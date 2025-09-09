# `PlayerInput.java`

Class inherits from `InputProcessor` a libgdx class and overrides methods relevant for the required input.

```java
public final class PlayerInput implements InputProcessor {...}
```

Here's how we will register input callbacks:

```java
    public static enum EInputAction {
        Main,
        EndTurn
    }

    private Map<EInputAction, Consumer<?>> inputMap = new HashMap<>();

    public PlayerInput() { }

    public <T> void registerInput(EInputAction action, Consumer<T> callback) {
        inputMap.put(action, callback);
    }
```

And the only two actions we have so far:

```java
    @Override
    public boolean keyDown(int keycode) {
        if(keycode == Input.Keys.Q) {
            Consumer<Integer> c = (Consumer<Integer>) inputMap.get(EInputAction.EndTurn);
            if(c != null) {
                c.accept(keycode);
            }
        }

	return true;
    }

    @Override
    public boolean touchUp(int x, int y, int pointer, int button) {
        if (button == Input.Buttons.LEFT) {
            Consumer<Vector3> c = (Consumer<Vector3>) inputMap.get(EInputAction.Main);
            if(c != null) {
                c.accept(new Vector3(x, y, 0));
            }
        }

        return true;
    }
```
