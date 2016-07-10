# Note:
 - FastAsyncWorldEdit (FAWE) is not a replacement for WorldEdit (WE). 
 - Using normal WE classes will have the same behavior with or without FAWE (it would just be faster). 
 - Having FAWE installed allows most classes to be used from an async thread.
 - The FAWE API offers some additional functionality not already present in WE.
 
##### I'll first go over some stuff in FAWE, then I'll include some normal WE examples:

# The FaweAPI
The FaweAPI has some various methods that may be useful:
 - getEditSessionBuilder
 - getTaskManager
 - wrapPlayer
 - createQueue
 - getWorld
 - upload
 - load
 - getMaskManagers
 - isMemoryLimited
 - getFastRandom
 - getRegions
 - cancelEdit
 - addMaskManager
 - getChangeSetFromFile
 - getBDFiles
 - getChangeSetFromDisk
 - checkVersion
 - fixLighting
 - addTask
 - addMemoryLimitedTask
 - addMemoryPlentifulTask
 - getTranslations

Source: https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/FaweAPI.java

See also: 
 - https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/object/FawePlayer.java

# Wrappers for Bukkit API
FAWE offers some async wrappers for the Bukkit API:
```Java
TaskManager.IMP.async(new Runnable() {
    @Override
    public void run() {
        AsyncWorld world = AsyncWorld.wrap(bukkitWorld);
        // AsyncWorld world = AsyncWorld.create(new WorldCreator("MyWorld")); // Or create a new world
        Block block = world.getBlockAt(0, 0, 0);
        block.setType(Material.BEDROCK);
        // When you are done
        world.commit();
    }
});
```
Source: https://github.com/boy0001/FastAsyncWorldedit/tree/master/bukkit0/src/main/java/com/boydti/fawe/bukkit/wrapper

See also:
 - https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/wrappers/PlayerWrapper.java
 - https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/wrappers/WorldWrapper.java

# The FaweQueue
The FaweQueue is a basic queue for modifying the world from async threads
 - Use it to modify whole chunks or individual blocks efficiently
 - See EditSession or AsyncWorld which will be easier to use but slower

```Java
// Auto queuing will mean blocks start to place before it is flushed
FaweQueue queue = FaweAPI.createQueue(worldName, autoQueue);
queue.setBlock(0, 0, 0, id, data);
queue.setBiome(0, 0, biome);
// Set entire chunks
FaweChunk<?> chunk = queue.getFaweChunk(5, 5);
chunk.fill(id, data);
chunk.addToQueue();
// Repeat the same for position
chunk = chunk.copy(true);
chunk.setLoc(queue, 5, 6);
chunk.addToQueue();
```

# Quickly run something on the main thread
With the FAWE TaskManager you can temporarily switch to the main thread to do something
```Java
// E.g. Get a player's inventory but you are on an async thread.
PlayerInventory inventory = TaskManager.IMP.sync(new RunnableVal<PlayerInventory>() {
    @Override
    public void run(PlayerInventory value) {
        this.value = player.getInventory();
    }
});
```
See: https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/util/TaskManager.java

# WE uses its own player and world objects
Getting the WE World object
```Java
// WE has its own classes for Player(s) and World(s) which will be needed
WorldEdit.getInstance().getServer().getWorlds();
// Or for Bukkit specifically
BukkitUtil.getLocalWorld(bukkitWorld);
```
Getting the player
```Java
// Bukkit
WorldEditPlugin worldEdit = (WorldEditPlugin) Bukkit.getServer().getPluginManager().getPlugin("WorldEdit");
worldedit.wrapPlayer(bukkitPlayer);
// Forge
ForgeWorldEdit.inst.wrap(entityPlayer);
// Alternative
FawePlayer.wrap(uuid or username or actor or player object here).getPlayer();
```

# Creating an EditSession:
The EditSession is a WE class which is used to make and record changes to a world.
 - If you just want to make simple block changes without history, see the FaweQueue or AsyncWorld example above
 - With FAWE, the EditSession (and most other WE classes) can be used off the main thread
```Java
// If no player is doing the changes
EditSession editSession = WorldEdit.getInstance().getEditSessionFactory().getEditSession(worldEditWorld, -1);
// For a specific player
editSession = WorldEdit.getInstance().getEditSessionFactory().getEditSession(worldEditWorld, -1, actor);
// If you have FAWE, the EditSessionBuilder is preferred as you can specify what functionality you need
editSession = new EditSessionBuilder(world)
// Any settings you want here
.build();

// Do stuff with the EditSession
editSession.setBlock(new Vector(x, y, z), new BaseBlock(id, data));
// All changes will have been made once flushQueue is called
editSession.flushQueue();
```

See: https://github.com/boy0001/FastAsyncWorldedit/blob/master/core/src/main/java/com/boydti/fawe/util/EditSessionBuilder.java

# Pasting a schematic
```Java
File file = new File("path/to/schematic");
boolean noAir = false;
boolean entities = true;
Vector position = new Vector(0, 0, 0);
SchematicFormat.getFormat(file).load(file).paste(editSession, position, noAir, entities);
editSession.flushQueue();

// If you have FAWE you could instead use this:
boolean allowUndo = true;
EditSession editSession = SCHEMATIC.load(file).paste(world, position, allowUndo, !noAir, (Transform) null);
```

# Undoing an EditSession
Where `editSession` is what you are undoing.
```Java
EditSession newEditSession = WorldEdit.getInstance().getEditSessionFactory().getEditSession(editSession.getWorld(), -1, null, null);
editSession.undo(newEditSession);
editSession.flushQueue();
```