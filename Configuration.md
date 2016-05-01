FAWE doesn't need any configuration to work well, however there are some options you can enable or tweak:
To reload fawe use the command: `/fawe`

```YML
# These limits only apply to anyone without fastmode/worldedit bypass enabled.
# Edits that exceed these limits will complete up to the limit, then cancel.
limits:
  # The "default" limit group affects those without a specific limit permission.  
  # To grant someone different limits, copy the default limits group
  # and give it a different name (e.g. newbie). Then give the user the limit 
  # permission node with that limit name (e.g. fawe.limit.newbie  )
  default:
    # Max number of block changes (e.g. by //copy).
    max-changes: 5000000
    # Max number of blocks checked (e.g. by //count that does not change blocks.)
    # A good value might be setting to the same as max-blocks.
    max-checks: 5000000
    # Allowed brush iterations
    max-iterations: 1000
    # Max allowed entities (e.g. cows)
    max-entities: 1337
    # Number of times a change can fail (e.g. if the player can't access that region)
    max-fails: 50000000
    # Blockstates include Banner, Beacon, BrewingStand, Chest, CommandBlock, 
    #  CreatureSpawner, Dispenser, Dropper, EndGateway, Furnace, Hopper, Jukebox, 
    #  NoteBlock, Sign, Skull, Structure
    max-blockstates: 1337
  # Example "newbie" limit group.
  #newbie:
  #  max-changes: 10000
  #  max-checks: 10000
  #  max-iterations: 1000
  #  max-entities: 1337
  #  max-fails: 0
  #  max-blockstates: 1337

# Set true to enable WorldEdit restrictions per region (e.g. PlotSquared or WorldGuard).
# To be allowed to WorldEdit in a region, users need the appropriate
#  fawe.<plugin>  permission. See the Permissions page for supported region plugins.
region-restrictions: true

# FAWE will start cancelling non-admin edits if used-memory % exceeds
#  this value.  Effects anyone who doesn't have bypass enabled
#  (e.g.  /wea , or fastmode //fast , or fawe.bypass permission ).
max-memory-percent: 95
# If fawe should try to prevent server crashes
crash-mitigation: true

# The command processor disables commands and can print some feedback to a user 
#  about why their edit failed.
command-processor: false
# With the following setting true, If region restrictions are enabled for a user
#  (region-restrictions=true AND user has appropriate fawe.<plugin> permission
#  AND region bypass is not enabled), then both pos1 and pos2 of the WorldEdit 
#  selection must be inside a region they can build in, otherwise they will
#  get an error msg.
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

# Configure WorldEdit clipboard
clipboard:
  # If the clipboard should be stored on disk instead of memory
  use-disk: false
  # Delete the clipboard on disk after 7 days
  delete-after-days: 7


# Configure the block placement queue
queue:
  # Increase or decrease queue intensity (0 = balance of performance / stability)
  extra-time-ms: 0
  # The time the queue can be idle before it is forced to start on edits which 
  #  are still in the preprocessing stage.
  # Should not need to change this.  Increasing it (positive value) too high 
  #  will probably cause the server to freeze, and decreasing it (negative value)
  #  may reduce load on the server but should not be necessary.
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

# Generic tick limiter (not necessarily WorldEdit related, but still useful)
tick-limiter:
  # Max physics per tick
  physics: 1337
  # Max item spawns per tick
  items: 1337
```