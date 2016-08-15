### Disclaimer
If you are just looking to make simple block changes to the world, you should use the [EditSession](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit-EditSession), or [AsyncWorld](https://github.com/boy0001/FastAsyncWorldedit/wiki/AsyncWorld) instead.


### The FaweQueue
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

### NMS methods
Further methods are available for supported platforms. You can cast the `FaweQueue` to an `NMSMappedFaweQueue` to access these.
More info:
https://github.com/boy0001/FastAsyncWorldedit/wiki/Light-API

