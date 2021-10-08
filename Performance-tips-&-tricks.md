If your python code is running too slow for your purposes (for example when you're planting trees in bulk or editing natural resources), you can try these tricks to make it faster.

## Async mode

When you enable async mode, all `create_*` methods will run much faster **(over 30x)**. As a side effect, these methods won't be evaluated in real time. if exception is thrown, it is logged in console and ignored.

This code example plants 100 trees in a row from starting clipboard point:

```
engine.async_mode = True

for i in range (0,100):
    game.create_tree(cb.pos + Vector(i*20,0,0), "treeForest")

engine.async_mode = False
```

This code finishes almost instantly, compared to when async mode is off.

Async mode settings persist over multiple script runs.

## Synchronous script execution

If synchronous script execution is enabled, the simulation freezes when the script is running. The benefit is that the script finishes around 3x faster. You can turn this setting on and off in mod options - `Execute scripts synchronously (requires engine restart)`.

Albeit they might sound similar, async mode above and synchronous script execution are two completely different things.