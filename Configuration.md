Here's a documented config.yml
```YML
// The max volume allowed in an edit (admins with WEA bypass this)
max-volume: 50000000
// If the memory usage is above this value, the plugin will cancel all non fastmode WorldEdits
max-memory-percent: 95
// Blocked commands (if the command processor is enabled)
command-blacklist:
- cs
- .s
- restore
- snapshot
- delchunks
- listchunks
// Enables command blocking and iteration limits
command-processor: false
// If a selection must be within the player's current mask (command processor must be enabled)
require-selection-in-mask: false
// Max number of iterations allowed to be applied to a brush
max-iterations: 1000
// The max entities allowed per edit (admins can bypass this)
max-entities: 1337
// The max blockstates (chests and such) allowed per edit (admins can bypass)
max-blockstates: 1337
// Crash mitigation will try to free up some memory when <1% is free
crash-mitigation: true
// If fawe should actively seek and fix bad lighting
fix-all-lighting: true
history:
  // Slower, but compresses history for decreased memory usage
  compress: false
  // Stores the history on disk rather than in memory
  use-disk: false
```