FAWE doesn't need any configuration to work well, however there are some options you can enabled or tweak:
To reload fawe use the command: `/fawe`

```YML
# These limits apply to anyone without fastmode/worldedit bypass enabled
limits:
  # No permission is needed for the default.
  # To grant someone a higher limit, give them fawe.limit.<group>
  # If an edit exceeds these limits, it will cancel (completed up to it''s current point)
  default:
    # Max number of block changes
    max-changes: 5000000
    # Number of times WorldEdit can check the block at a location
    max-checks: 5000000
    # Allowed brush iterations
    max-iterations: 1000
    # Max allowed entities (e.g. cows)
    max-entities: 1337
    # Number of times a change can fail (e.g. if the player can''t access that region)
    max-fails: 50000000
    # Blockstates include Banner, Beacon, BrewingStand, Chest, CommandBlock, 
    #  CreatureSpawner, Dispenser, Dropper, EndGateway, Furnace, Hopper, Jukebox, 
    #  NoteBlock, Sign, Skull, Structure
    max-blockstates: 1337

# If region restrictions should be enabled (e.g. PlotSquared)
# To be allowed to WorldEdit in a region users need fawe.<plugin>
# See the Permissions page for supported region plugins.
region-restrictions: true

# The maximum used memory before fawe starts cancelling non-admin edits.
max-memory-percent: 95
# If fawe should try to prevent server crashes
crash-mitigation: true

# The command processor disables commands and can print some feedback to a user 
#  about why their edit failed.
command-processor: false
require-selection-in-mask: false
command-blacklist:
- cs
- .s
- restore
- snapshot
- delchunks
- listchunks

# Configure WorldEdit history (undo/redo)
history:
  # Should history be saved on disk (frees up a lot of memory and persists restarts)
  use-disk: false
  # Delete history on disk after 7 days
  delete-after-days: 7
  # The buffer size used for the default history compression
  buffer-size: 531441
  # Should further compression be enabled? (Slower but can save a lot of memory)
  compress: false

  # The maximum time in milliseconds to wait for a chunk to load for an edit.
  #  (50ms = 1 server tick, 0 = Fastest).
  #  The default value of 100 should be safe for most cases.
  #
  # Actions which require loaded chunks (e.g. copy) which do not load in time 
  #  will use the last chunk as filler, which may appear as bands of duplicated blocks.
  # Actions usually wait about 25-50ms for the chunk to load, more if the server is lagging.
  # A value of 100ms does not force it to wait 100ms if the chunk loads in 10ms.
  #
  # This value is a timeout in case a chunk is never going to load (for whatever odd reason).
  # If the action times out, the operation continues by using the previous chunk as filler,
  #  and displaying an error message.  In this case, either copy a smaller section,
  #  or increase chunk-wait-ms.
  # A value of 0 is faster simply because it doesn't bother loading the chunks or waiting.
  chunk-wait-ms: 100

# Configure the block placement queue
queue:
  # Increase or decrease queue intensity (0 = balance of performance / stability)
  extra-time-ms: 0
  # The time the queue can be idle before it is forced to start on edits which 
  #  are still in the preprocessing stage.
  max-wait-ms: 1000
  # Discard edits which have been idle for a certain amount of time (e.g. a plugin creates
  #  an EditSession but never does anything with it).
  discard-after-ms: 60000
  # If the global queue is above the target size, it will begin on edits still in the
  #  preprocessing stage.  FAWE is most efficient when edits have finished preprocessing,
  #  but larger edits may use too much memory to let them finish.
  target-size: 64

extent:
  # Don't bug console when these plugins slow down WorldEdit operations
  allowed-plugins:
  - CoreProtect

lighting:
  # If chunk lighting should be done asynchronously
  async: true
  # If all lighting should be fixed in a chunk that is edited
  fix-all: true
```