# API

`com.heonezen.raytrace.api.RaytraceAPI` is the whole surface. It answers one question - *what does this player see right now?* - and
lets you change the answer for one cell or one player.

The API is the same on all three builds. Only the types differ: the plugin takes Bukkit's `Player`, `Entity` and `World`; the mods
take the game's own objects passed as `Object`, because they compile against no Minecraft version.

## Getting the instance

```java
RaytraceAPI api = RaytraceAPI.get();
if (api == null) {
    // Raytrace is not running: not installed, disabled, or the server has not started yet.
    return;
}
```

`get()` returns null until the server has started and after it stops. `isAvailable()` is the same check as a boolean. Both are
safe to call from any thread, and both are cheap - call them where you need them instead of caching the instance across a reload.

## The contract

- **Reads are thread-safe.** `isBlockVisible`, `isBlockHidden`, `isEntityVisible`, `isEntityHidden`, `isWorldProtected` and
  `isBypassed` may be called from any thread.
- **Writes are not.** `forceRevealBlock` and `resetPlayer` must run on the server's main thread; on Folia, on the thread that owns
  that player's region.
- **A wrong object is a mistake, not a crash.** The mods take `Object`, so a `ServerLevel` passed where a `ServerPlayer` belongs
  throws `IllegalArgumentException` naming the type it got, instead of a `NullPointerException` from inside the engine.
- **Nothing is persisted.** The API changes what a client is sent now; a restart, a reload or a world change resets it.

## Methods

| Method | Returns | Meaning |
| --- | --- | --- |
| `isAvailable()` | `boolean` | whether Raytrace is running |
| `get()` | `RaytraceAPI` or null | the instance |
| `isBypassed(player)` | `boolean` | spectator, or `raytrace.bypass` (re-read every 2 s) |
| `isBlockVisible(viewer, x, y, z)` | `boolean` | the viewer has earned the cell holding that block |
| `isBlockHidden(viewer, x, y, z)` | `boolean` | the opposite |
| `isEntityVisible(viewer, entity)` | `boolean` | that entity is currently sent to that viewer |
| `isEntityHidden(viewer, entity)` | `boolean` | the opposite |
| `isWorldProtected(world)` | `boolean` | the protection is on in that world |
| `forceRevealBlock(viewer, x, y, z)` | `void` | reveal the cell holding that block to that viewer now |
| `resetPlayer(player)` | `void` | re-evaluate everything for that player, as on a teleport |

## Examples

### A command that reports what a player sees

```java
public final class SeeCommand implements CommandExecutor {
    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (!(sender instanceof Player player) || args.length != 3) {
            return true;
        }
        RaytraceAPI api = RaytraceAPI.get();
        if (api == null) {
            player.sendMessage("Raytrace is not running.");
            return true;
        }
        int x = Integer.parseInt(args[0]);
        int y = Integer.parseInt(args[1]);
        int z = Integer.parseInt(args[2]);
        player.sendMessage("real: " + api.isBlockVisible(player, x, y, z)
                + ", hidden: " + api.isBlockHidden(player, x, y, z)
                + ", bypassed: " + api.isBypassed(player));
        return true;
    }
}
```

### After your own teleport

A teleport the server did not perform itself (a plugin's `/spawn`, a portal of your own, a region change) leaves Raytrace's view of
the player where it was. Tell it:

```java
// on the player's thread, after the move
RaytraceAPI api = RaytraceAPI.get();
if (api != null) {
    api.resetPlayer(player);                 // re-evaluate everything, as on a vanilla teleport
    api.forceRevealBlock(player, x, y, z);   // and show the destination at once
}
```

`resetPlayer` keeps what the player already earned in the same world and starts from scratch in a new one.

### Counting what a player cannot see

```java
RaytraceAPI api = RaytraceAPI.get();
if (api == null) {
    return 0;
}
int hidden = 0;
for (Entity entity : player.getNearbyEntities(64, 64, 64)) {
    if (api.isEntityHidden(player, entity)) {
        hidden++;
    }
}
return hidden;
```

This is a read, so it is safe off the main thread - but `getNearbyEntities` is not, so call it where your platform allows.

### Revealing a region

`forceRevealBlock` reveals the cell that contains the block, so step by the cell size (`grids.blocks.size`, 8 by default) to cover
an area:

```java
RaytraceAPI api = RaytraceAPI.get();
if (api != null && api.isWorldProtected(level)) {
    int cell = 8;   // your grids.blocks.size
    for (int dx = -1; dx <= 1; dx++) {
        for (int dz = -1; dz <= 1; dz++) {
            api.forceRevealBlock(player, x + dx * cell, y, z + dz * cell);
        }
    }
}
```

### Showing the player whether the block they look at is real

```java
// once a second, on the server thread
Block block = player.getTargetBlockExact(5);
if (block != null) {
    boolean real = api.isBlockVisible(player, block.getX(), block.getY(), block.getZ());
    player.sendActionBar(Component.text(real ? "real" : "fake"));
}
```

## Wiring it up

| Build | What your project needs |
| --- | --- |
| Paper / Folia | `depend: [Raytrace]` in `plugin.yml`, Raytrace jar as `provided` |
| Fabric | `"depends": {"raytrace": ">=1.0.5"}` in `fabric.mod.json`, jar as `compileOnly` |
| NeoForge | `[[dependencies.you]] modId="raytrace"` in `neoforge.mods.toml`, jar as `compileOnly` |

The `depend` is not optional on Paper: it is what puts both plugins in one class loader group, so `RaytraceAPI` resolves to
Raytrace's own class and `get()` returns its instance. Without it you get a `NoClassDefFoundError`, or a second copy of the class
whose `get()` is always null.

## What the API does not do

- It does not change the world. Raytrace only changes what each client is sent; the server's blocks are untouched.
- It does not let you hide or show an arbitrary entity permanently. Entity visibility is decided by the ray checks every scan.
- It does not survive a reload: after `/raytrace reload` every player is re-masked and re-evaluated.
- It does not expose the engine. `RaytraceEngine` and `RaytraceConfig` are internal; the constructor that takes them is for the
  build itself.
