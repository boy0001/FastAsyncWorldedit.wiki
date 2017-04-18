## Overview
This page is generated from the source. Click one of the edit buttons below to modify a command class. You will need to find the parts which correspond to the documentation. Command documentation will be consistent with what is available ingame

To view this information ingame use `//help [category|command]`
## Command Syntax     
 - `<arg>` - A required parameter     
 - `[arg]` - An optional parameter     
 - `<arg1|arg2>` - Multiple parameters options     
 - `<arg=value>` - Default or suggested value     
 - `-a` - A command flag e.g. `//<command> -a [flag-value]`
## See also
 - [Masks](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit---FAWE-mask-list)
 - [Patterns](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit-and-FAWE-patterns)
 - [Transforms](https://github.com/boy0001/FastAsyncWorldedit/wiki/Transforms)

## Content
 - [`World Edit Commands`](#World-Edit-Commands-)  (Updating, informational, debug and help commands)
 - [`General Commands`](#General-Commands-)  (Player toggles, settings and item info)
 - [`Utility Commands`](#Utility-Commands-)  (Various utility commands: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Utilities))
 - [`Region Commands`](#Region-Commands-)  (Commands that operate on regions: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Region_operations))
 - [`Selection Commands`](#Selection-Commands-)  (Change your selection points, mode or view info about your selection: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Selection))
 - [`History Commands`](#History-Commands-)  (Commands to undo, redo, and clear history: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Features#History))
 - [`Schematic Commands`](#Schematic-Commands-)  (Commands that work with schematic files)
 - [`Clipboard Commands`](#Clipboard-Commands-)  (Related commands to copy and pasting blocks: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Clipboard))
 - [`Generation Commands`](#Generation-Commands-)  (Create structures and features: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Generation))
 - [`Biome Commands`](#Biome-Commands-)  (Change, list and inspect biomes)
 - [`Tool Commands`](#Tool-Commands-)  (Bind functions to held items: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Tools))
 - [`Tool Util Commands`](#Tool-Util-Commands-)  (Tool commands)
 - [`Brush Commands`](#Brush-Commands-)  (Commands to build and draw from far away: [More Info](https://github.com/boy0001/FastAsyncWorldedit/wiki/Brushes))
 - [`Anvil Commands`](#Anvil-Commands-)  (Manipulate billions of blocks: [More Info](https://github.com/boy0001/FastAsyncWorldedit/wiki/Anvil-API))
 - [`Super Pickaxe Commands`](#Super-Pickaxe-Commands-)  (Super-pickaxe commands: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Super_pickaxe))
 - [`Navigation Commands`](#Navigation-Commands-)  (Commands for moving the player around: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Getting_around))
 - [`Snapshot Commands`](#Snapshot-Commands-)  (List, load and view information related to snapshots)
 - [`Snapshot Util Commands`](#Snapshot-Util-Commands-)  ([More Info](http://wiki.sk89q.com/wiki/WorldEdit/Snapshots))
 - [`Scripting Commands`](#Scripting-Commands-)  (Run craftscripts: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Scripting))
 - [`Chunk Commands`](#Chunk-Commands-)  ([legacy] Inspect chunks: [More Info](http://wiki.sk89q.com/wiki/WorldEdit/Chunk_tools))

#### Uncategorized
| Aliases | Permission | flags | Usage |
| --- | --- | --- | --- |
| //cancel | fawe.cancel | | Cancels your current operations |
| /plot replaceall | plots.replaceall | | Replace all blocks in the plot world |
| /plot createfromimage | plots.createfromimage | | Starts world creation from a heightmap image: [More Info](https://www.youtube.com/watch?v=cJZk1GTig7A) |

---
### **World Edit Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/WorldEditCommands.java)

---

#### `/we threads `
**Perm**: `worldedit.threads`    
**Desc**: Print all thread stacks    
#### `/we version `
**Desc**: Get WorldEdit/FAWE version    
#### `/we help [<command>]`
**Perm**: `worldedit.help`    
**Desc**: Displays help for WorldEdit commands    
#### `/we reload `
**Perm**: `worldedit.reload`    
**Desc**: Reload configuration    
#### `/we cui `
**Desc**: Complete CUI handshake (internal usage)    
#### `/we debugpaste `
**Perm**: `worldedit.debugpaste`    
**Desc**: Upload debug information to hastebin.com    
#### `/we changelog `
**Perm**: `worldedit.changelog`    
**Desc**: View the FAWE changelog    
#### `/we tz [timezone]`
**Desc**: Set your timezone for snapshots    

---

### **General Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/GeneralCommands.java)

---

#### `//tips `
**Desc**: Toggle WorldEdit tips    
#### `//fast [on|off]`
**Perm**: `worldedit.fast`    
**Desc**: Toggles WorldEdit undo    
#### `//gtransform [transform]`
**Perm**: `worldedit.global-trasnform`    
**Desc**: Set the global transform    
#### `//gsmask [mask]`
**Perm**: `worldedit.global-mask`    
**Desc**: Set the global source mask    
#### `//toggleplace `
**Desc**: Switch between your position and pos1 for placement    
#### `//gmask [mask]`
**Perm**: `worldedit.global-mask`    
**Desc**: Set the global mask    
#### `//searchitem <query> [-b] [-i]`
**Desc**: Searches for an item.<br />Flags:<br />  -b only search for blocks<br />  -i only search for items    

---

### **Utility Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/UtilityCommands.java)

---

#### `/remove <type> <radius>`
**Perm**: `worldedit.remove`    
**Desc**: Remove all entities of a type    
#### `//fill <block> <radius> [depth]`
**Perm**: `worldedit.fill`    
**Desc**: Fill a hole    
#### `//help [<command>]`
**Perm**: `worldedit.help`    
**Desc**: Displays help for WorldEdit commands    
#### `//removebelow [size] [height]`
**Perm**: `worldedit.removebelow`    
**Desc**: Remove blocks below you.    
#### `//removeabove [size] [height]`
**Perm**: `worldedit.removeabove`    
**Desc**: Remove blocks above your head.    
#### `//removenear <block> [size]`
**Perm**: `worldedit.removenear`    
**Desc**: Remove blocks near you.    
#### `//thaw [radius]`
**Perm**: `worldedit.thaw`    
**Desc**: Thaws the area    
#### `//green [radius] [-f]`
**Perm**: `worldedit.green`    
**Desc**: Greens the area    
#### `//snow [radius]`
**Perm**: `worldedit.snow`    
**Desc**: Simulates snow    
#### `//fillr <block> <radius> [depth]`
**Perm**: `worldedit.fill.recursive`    
**Desc**: Fill a hole recursively    
#### `//drain <radius>`
**Perm**: `worldedit.drain`    
**Desc**: Drain a pool    
#### `//fixlava <radius>`
**Perm**: `worldedit.fixlava`    
**Desc**: Fix lava to be stationary    
#### `//calc <expression>`
**Perm**: `worldedit.calc`    
**Desc**: Evaluate a mathematical expression    
#### `//ex [radius]`
**Perm**: `worldedit.extinguish`    
**Desc**: Extinguish nearby fire    
#### `//fixwater <radius>`
**Perm**: `worldedit.fixwater`    
**Desc**: Fix water to be stationary    
#### `/butcher [radius] [-p] [-l] [-a] [-n] [-g] [-b] [-t] [-f] [-r]`
**Perm**: `worldedit.butcher`    
**Desc**: Kills nearby mobs, based on radius, if none is given uses default in configuration.<br />Flags:<br />  -p also kills pets.<br />  -n also kills NPCs.<br />  -g also kills Golems.<br />  -a also kills animals.<br />  -b also kills ambient mobs.<br />  -t also kills mobs with name tags.<br />  -f compounds all previous flags.<br />  -r also destroys armor stands.<br />  -l currently does nothing.    
#### `//replacenear <size> <from-id> <to-id> [-f]`
**Perm**: `worldedit.replacenear`    
**Desc**: Replace nearby blocks    

---

### **Region Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/RegionCommands.java)

---

#### `//replace [from-block] <to-block> [-f]`
**Perm**: `worldedit.region.replace`    
**Desc**: Replace all blocks in the selection with another    
#### `//stack [count] [direction] [-s] [-a] [-m]`
**Perm**: `worldedit.region.stack`    
**Desc**: Repeats the contents of the selection.<br />Flags:<br />  -s shifts the selection to the last stacked copy<br />  -a skips air blocks    
#### `//set [pattern]`
**Perm**: `worldedit.region.set`    
**Desc**: Set all blocks within selection    
#### `//faces <block>`
**Perm**: `worldedit.region.faces`    
**Desc**: Build the walls, ceiling, and floor of a selection    
#### `//fall [replace] [-m]`
**Perm**: `worldedit.region.fall`    
**Desc**: Make the blocks in the selection fall<br />The -m flag will only fall within the vertical selection.    
#### `//center <block>`
**Perm**: `worldedit.region.center`    
**Desc**: Set the center block(s)    
#### `//hollow [<thickness>[ <block>]]`
**Perm**: `worldedit.region.hollow`    
**Desc**: Hollows out the object contained in this selection.<br />Optionally fills the hollowed out part with the given block.<br />Thickness is measured in manhattan distance.    
#### `//deform <expression> [-r] [-o]`
**Perm**: `worldedit.region.deform`    
**Desc**: Deforms a selected region with an expression<br />The expression is executed for each block and is expected<br />to modify the variables x, y and z to point to a new block<br />to fetch. See also tinyurl.com/wesyntax.    
#### `//forest [type] [density]`
**Perm**: `worldedit.region.forest`    
**Desc**: Make a forest within the region    
#### `//wer `
**Perm**: `fawe.worldeditregion`    
**Desc**: Select your current allowed region    
#### `//wea `
**Perm**: `fawe.admin`    
**Desc**: Bypass region restrictions    
#### `//smooth [iterations] [-n]`
**Perm**: `worldedit.region.smoothsnow`    
**Desc**: Smooths the elevation in the selection.<br />The -n flag makes it only consider naturally occuring blocks.<br />The -s flag makes it only consider snow.    
#### `//naturalize `
**Perm**: `worldedit.region.naturalize`    
**Desc**: 3 layers of dirt on top then rock below    
#### `//flora [density]`
**Perm**: `worldedit.region.flora`    
**Desc**: Make flora within the region    
#### `//move [count] [direction] [leave-id] [-s]`
**Perm**: `worldedit.region.move`    
**Desc**: Moves the contents of the selection.<br />The -s flag shifts the selection to the target location.<br />Optionally fills the old location with <leave-id>.    
#### `//walls <block>`
**Perm**: `worldedit.region.walls`    
**Desc**: Build the four sides of the selection    
#### `//regen [biome] [seed]`
**Perm**: `worldedit.regen`    
**Desc**: Regenerates the contents of the current selection.<br />This command might affect things outside the selection,<br />if they are within the same chunk.    
#### `//lay <block>`
**Perm**: `worldedit.region.overlay`    
**Desc**: Set the top block in the region    
#### `//overlay <block>`
**Perm**: `worldedit.region.overlay`    
**Desc**: Set a block on top of blocks in the region    
#### `//removelight `
**Perm**: `worldedit.light.remove`    
**Desc**: Removing lighting in a selection    
#### `//fixlighting `
**Perm**: `worldedit.light.fix`    
**Desc**: Get the light at a position    
#### `//setskylight `
**Perm**: `worldedit.light.set`    
**Desc**: Set sky lighting in a selection    
#### `//line <block> [thickness] [-h]`
**Perm**: `worldedit.region.line`    
**Desc**: Draws a line segment between cuboid selection corners.<br />Can only be used with cuboid selections.<br />Flags:<br />  -h generates only a shell    
#### `//curve <block> [thickness] [-h]`
**Perm**: `worldedit.region.curve`    
**Desc**: Draws a spline through selected points.<br />Can only be used with convex polyhedral selections.<br />Flags:<br />  -h generates only a shell    
#### `//getlighting `
**Perm**: `worldedit.light.fix`    
**Desc**: Get the light at a position    
#### `//setblocklight `
**Perm**: `worldedit.light.set`    
**Desc**: Set block lighting in a selection    
#### `//nbtinfo `
**Perm**: `worldedit.nbtinfo`    
**Desc**: View nbt info for a block    

---

### **Selection Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/SelectionCommands.java)

---

#### `//count <block> [-d]`
**Perm**: `worldedit.analysis.count`    
**Desc**: Counts the number of a certain type of block    
#### `//size  [-c]`
**Perm**: `worldedit.selection.size`    
**Desc**: Get information about the selection    
#### `//expand <amount> [reverse-amount] <direction>`
**Perm**: `worldedit.selection.expand`    
**Desc**: Expand the selection area    
#### `//shift <amount> [direction]`
**Perm**: `worldedit.selection.shift`    
**Desc**: Shift the selection area    
#### `//sel [cuboid|extend|poly|ellipsoid|sphere|cyl|convex] [-d]`
**Desc**: Choose a region selector    
#### `//pos1 [coordinates]`
**Perm**: `worldedit.selection.pos`    
**Desc**: Set position 1    
#### `//pos2 [coordinates]`
**Perm**: `worldedit.selection.pos`    
**Desc**: Set position 2    
#### `//inset <amount> [-h] [-v]`
**Perm**: `worldedit.selection.inset`    
**Desc**: Contracts the selection by the given amount in all directions.<br />Flags:<br />  -h only contract horizontally<br />  -v only contract vertically    
#### `/toggleeditwand `
**Perm**: `worldedit.wand.toggle`    
**Desc**: Toggle functionality of the edit wand    
#### `//wand `
**Perm**: `worldedit.wand`    
**Desc**: Get the wand object    
#### `//distr  [-c] [-d]`
**Perm**: `worldedit.analysis.distr`    
**Desc**: Gets the distribution of blocks in the selection.<br />The -c flag gets the distribution of your clipboard.<br />The -d flag separates blocks by data    
#### `//hpos2 `
**Perm**: `worldedit.selection.hpos`    
**Desc**: Set position 2 to targeted block    
#### `//outset <amount> [-h] [-v]`
**Perm**: `worldedit.selection.outset`    
**Desc**: Expands the selection by the given amount in all directions.<br />Flags:<br />  -h only expand horizontally<br />  -v only expand vertically    
#### `//hpos1 `
**Perm**: `worldedit.selection.hpos`    
**Desc**: Set position 1 to targeted block    
#### `//chunk [x,z coordinates] [-s] [-c]`
**Perm**: `worldedit.selection.chunk`    
**Desc**: Set the selection to the chunk you are currently in.<br />With the -s flag, your current selection is expanded<br />to encompass all chunks that are part of it.<br /><br />Specifying coordinates will use those instead of your<br />current position. Use -c to specify chunk coordinates,<br />otherwise full coordinates will be implied.<br />(for example, the coordinates 5,5 are the same as -c 0,0)    
#### `//contract <amount> [reverse-amount] [direction]`
**Perm**: `worldedit.selection.contract`    
**Desc**: Contract the selection area    

---

### **History Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/HistoryCommands.java)

---

#### `//clearhistory `
**Perm**: `worldedit.history.clear`    
**Desc**: Clear your history    
#### `//redo [times] [player]`
**Perm**: `worldedit.history.redo`    
**Desc**: Redoes the last action (from history)    
#### `//undo [times] [player]`
**Perm**: `worldedit.history.undo`    
**Desc**: Undoes the last action    
#### `//frb <user=Empire92> <radius=5> <time=3d4h>`
**Perm**: `worldedit.history.rollback`    
**Desc**: Undo a specific edit. The time uses s, m, h, d, y.    

---

### **Schematic Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/SchematicCommands.java)

---

#### `/load [<format>] <filename>`
**Perm**: `worldedit.clipboard.load`, `worldedit.schematic.load`, `worldedit.schematic.upload`    
**Desc**: Load a schematic into your clipboard    
#### `/delete <filename>`
**Perm**: `worldedit.schematic.delete`    
**Desc**: Delete a schematic from the schematic list    
#### `/list  [-d] [-n] [-p]`
**Perm**: `worldedit.schematic.list`    
**Desc**: List all schematics in the schematics directory<br /> -d sorts by date, oldest first<br /> -n sorts by date, newest first<br /> -p <page> prints the requested page    
#### `/save [<format>] <filename>`
**Perm**: `worldedit.clipboard.save`, `worldedit.schematic.save`    
**Desc**: Save a schematic into your clipboard    
#### `/loadall [<format>] <filename|url>`
**Perm**: `worldedit.clipboard.load`, `worldedit.schematic.load`, `worldedit.schematic.upload`    
**Desc**: Load multiple clipboards (paste will randomly choose one)    
#### `/formats `
**Perm**: `worldedit.schematic.formats`    
**Desc**: List available formats    

---

### **Clipboard Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/ClipboardCommands.java)

---

#### `//copy  [-e] [-m]`
**Perm**: `worldedit.clipboard.copy`    
**Desc**: Copy the selection to the clipboard<br />Flags:<br />  -e controls whether entities are copied<br />  -m sets a source mask so that excluded blocks become air<br />WARNING: Pasting entities cannot yet be undone!    
#### `//flip [<direction>]`
**Perm**: `worldedit.clipboard.flip`    
**Desc**: Flips the contents of the clipboard across the point from which the copy was made.    
#### `//rotate <y-axis> [<x-axis>] [<z-axis>]`
**Perm**: `worldedit.clipboard.rotate`    
**Desc**: Non-destructively rotate the contents of the clipboard.<br />Angles are provided in degrees and a positive angle will result in a clockwise rotation. Multiple rotations can be stacked. Interpolation is not performed so angles should be a multiple of 90 degrees.    
#### `//lazycopy  [-e] [-m]`
**Perm**: `worldedit.clipboard.lazycopy`    
**Desc**: Lazily copy the selection to the clipboard<br />Flags:<br />  -e controls whether entities are copied<br />  -m sets a source mask so that excluded blocks become air<br />WARNING: Pasting entities cannot yet be undone!    
#### `//lazycut  [-e] [-m]`
**Perm**: `worldedit.clipboard.lazycut`    
**Desc**: Lazily cut the selection to the clipboard<br />Flags:<br />  -e controls whether entities are cut<br />  -m sets a source mask so that excluded blocks become air<br />WARNING: Pasting entities cannot yet be undone!    
#### `//cut [leave-id] [-e] [-m]`
**Perm**: `worldedit.clipboard.cut`    
**Desc**: Copy the selection to the clipboard<br />Flags:<br />  -e controls whether entities are copied<br />  -m sets a source mask so that excluded blocks become air<br />WARNING: Cutting and pasting entities cannot yet be undone!    
#### `/download `
**Perm**: `worldedit.clipboard.download`    
**Desc**: Downloads your clipboard through the configured web interface    
#### `/asset [category]`
**Perm**: `worldedit.clipboard.asset`    
**Desc**: Saves your clipboard to the asset web interface    
#### `//paste  [-s] [-a] [-o]`
**Perm**: `worldedit.clipboard.paste`    
**Desc**: Pastes the clipboard's contents.<br />Flags:<br />  -a skips air blocks<br />  -o pastes at the original position<br />  -s selects the region after pasting    
#### `/clearclipboard `
**Perm**: `worldedit.clipboard.clear`    
**Desc**: Clear your clipboard    
#### `//place  [-s] [-a] [-o]`
**Perm**: `worldedit.clipboard.place`    
**Desc**: Places the clipboard's contents without applying transformations (e.g. rotate).<br />Flags:<br />  -a skips air blocks<br />  -o pastes at the original position<br />  -s selects the region after pasting    

---

### **Generation Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/GenerationCommands.java)

---

#### `//generate <block> <expression> [-h] [-r] [-o] [-c]`
**Perm**: `worldedit.generation.shape`    
**Desc**: Generates a shape according to a formula that is expected to<br />return positive numbers (true) if the point is inside the shape<br />Optionally set type/data to the desired block.<br />Flags:<br />  -h to generate a hollow shape<br />  -r to use raw minecraft coordinates<br />  -o is like -r, except offset from placement.<br />  -c is like -r, except offset selection center.<br />If neither -r nor -o is given, the selection is mapped to -1..1<br />See also tinyurl.com/wesyntax.    
#### `//sphere <block> <radius>[,<radius>,<radius>] [raised?] [-h]`
**Perm**: `worldedit.generation.sphere`    
**Desc**: Generates a filled sphere.<br />By specifying 3 radii, separated by commas,<br />you can generate an ellipsoid. The order of the ellipsoid radii<br />is north/south, up/down, east/west.    
#### `//cyl <block> <radius>[,<radius>] [height] [-h]`
**Perm**: `worldedit.generation.cylinder`    
**Desc**: Generates a cylinder.<br />By specifying 2 radii, separated by a comma,<br />you can generate elliptical cylinders.<br />The 1st radius is north/south, the 2nd radius is east/west.    
#### `//ore <mask> <pattern> <size> <freq> <rarity> <minY> <maxY>`
**Perm**: `worldedit.generation.cylinder`    
**Desc**: Generates ores    
#### `//caves [size=8] [freq=40] [rarity=7] [minY=8] [maxY=127] [sysFreq=1] [sysRarity=25] [pocketRarity=0] [pocketMin=0] [pocketMax=3]`
**Perm**: `worldedit.generation.caves`    
**Desc**: Generates a cave network    
#### `//ores `
**Perm**: `worldedit.generation.cylinder`    
**Desc**: Generates ores    
#### `//hcyl <pattern> <radius>[,<radius>] [height]`
**Perm**: `worldedit.generation.cylinder`    
**Desc**: Generates a hollow cylinder.<br />By specifying 2 radii, separated by a comma,<br />you can generate elliptical cylinders.<br />The 1st radius is north/south, the 2nd radius is east/west.    
#### `//hsphere <block> <radius>[,<radius>,<radius>] [raised?]`
**Perm**: `worldedit.generation.sphere`    
**Desc**: Generates a hollow sphere.<br />By specifying 3 radii, separated by commas,<br />you can generate an ellipsoid. The order of the ellipsoid radii<br />is north/south, up/down, east/west.    
#### `/pumpkins [size]`
**Perm**: `worldedit.generation.pumpkins`    
**Desc**: Generate pumpkin patches    
#### `//generatebiome <biome> <expression> [-h] [-r] [-o] [-c]`
**Perm**: `worldedit.generation.shape`, `worldedit.biome.set`    
**Desc**: Generates a shape according to a formula that is expected to<br />return positive numbers (true) if the point is inside the shape<br />Sets the biome of blocks in that shape.<br />Flags:<br />  -h to generate a hollow shape<br />  -r to use raw minecraft coordinates<br />  -o is like -r, except offset from placement.<br />  -c is like -r, except offset selection center.<br />If neither -r nor -o is given, the selection is mapped to -1..1<br />See also tinyurl.com/wesyntax.    
#### `/forestgen [size] [type] [density]`
**Perm**: `worldedit.generation.forest`    
**Desc**: Generate a forest    
#### `//hpyramid <block> <size>`
**Perm**: `worldedit.generation.pyramid`    
**Desc**: Generate a hollow pyramid    
#### `//pyramid <block> <size> [-h]`
**Perm**: `worldedit.generation.pyramid`    
**Desc**: Generate a filled pyramid    

---

### **Biome Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/BiomeCommands.java)

---

#### `//setbiome <biome> [-p]`
**Perm**: `worldedit.biome.set`    
**Desc**: Set the biome of the region.<br />By default use all the blocks contained in your selection.<br />-p use the block you are currently in    
#### `/biomeinfo  [-p] [-t]`
**Perm**: `worldedit.biome.info`    
**Desc**: Get the biome of the block.<br />By default use all the blocks contained in your selection.<br />-t use the block you are looking at.<br />-p use the block you are currently in    
#### `/biomelist [page]`
**Perm**: `worldedit.biome.list`    
**Desc**: Gets all biomes available.    

---

### **Tool Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/ToolCommands.java)

---

#### `/tool tree [type]`
**Perm**: `worldedit.tool.tree`    
**Desc**: Tree generator tool    
#### `/tool repl <block>`
**Perm**: `worldedit.tool.replacer`    
**Desc**: Block replacer tool    
#### `/tool info `
**Perm**: `worldedit.tool.info`    
**Desc**: Block information tool    
#### `/tool inspect `
**Perm**: `worldedit.tool.inspect`    
**Desc**: Chooses the inspect brush    
#### `/tool floodfill <pattern> <range>`
**Perm**: `worldedit.tool.flood-fill`    
**Desc**: Flood fill tool    
#### `/tool none `
**Desc**: Unbind a bound tool from your current item    
#### `/tool cycler `
**Perm**: `worldedit.tool.data-cycler`    
**Desc**: Block data cycler tool    
#### `/tool deltree `
**Perm**: `worldedit.tool.deltree`    
**Desc**: Floating tree remover tool    
#### `/tool farwand `
**Perm**: `worldedit.tool.farwand`    
**Desc**: Wand at a distance tool    
#### `/tool lrbuild <leftclick block> <rightclick block>`
**Perm**: `worldedit.tool.lrbuild`    
**Desc**: Long-range building tool    

---

### **Tool Util Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/ToolUtilCommands.java)

---

#### `/size [pattern]`
**Perm**: `worldedit.brush.options.size`    
**Desc**: Set the brush size    
#### `/mask [mask]`
**Perm**: `worldedit.brush.options.mask`    
**Desc**: Set the brush mask    
#### `/range [pattern]`
**Perm**: `worldedit.brush.options.range`    
**Desc**: Set the brush range    
#### `/transform [transform]`
**Perm**: `worldedit.brush.options.transform`    
**Desc**: Set the brush transform    
#### `/mat [pattern]`
**Perm**: `worldedit.brush.options.material`    
**Desc**: Set the brush material    
#### `// [on|off]`
**Perm**: `worldedit.superpickaxe`    
**Desc**: Toggle the super pickaxe function    
#### `/smask [mask]`
**Perm**: `worldedit.brush.options.mask`    
**Desc**: Set the brush mask    

---

### **Brush Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/BrushCommands.java)

---

#### `/brush target [mode]`
**Desc**: Toggle between different target modes    
#### `/brush copypaste [depth]`
**Perm**: `worldedit.brush.copy`    
**Desc**: Left click the base of an object to copy.<br />Right click to paste<br />The -r flag Will apply random rotation on paste    
#### `/brush command <radius> [cmd1;cmd2...]`
**Perm**: `worldedit.brush.command`    
**Desc**: Right click executes the command at the position.    
#### `/brush height [radius] [file|#clipboard|null] [rotation] [yscale] [-h]`
**Perm**: `worldedit.brush.height`    
**Desc**: This brush raises and lowers land.<br />The -r flag enables random off-axis rotation<br />The -l flag will work on snow layers    
#### `/brush stencil <pattern> [radius] [file|#clipboard|null] [rotation] [yscale]`
**Perm**: `worldedit.brush.stencil`    
**Desc**: Chooses the stencil brush.<br />The -w flag will only apply at maximum saturation<br />The -r flag will apply random rotation    
#### `/brush layer <radius> <pattern1> <patern2> <pattern3>...`
**Perm**: `worldedit.brush.layer`    
**Desc**: Chooses the layer brush.    
#### `/brush pull [radius]`
**Perm**: `worldedit.brush.pull`    
**Desc**: Chooses the raise brush    
#### `/brush smooth [size] [iterations] [-n]`
**Perm**: `worldedit.brush.smooth`    
**Desc**: Chooses the terrain softener brush.<br />The -n flag makes it only consider naturally occurring blocks.    
#### `/brush recursive <pattern-to> [radius]`
**Perm**: `worldedit.brush.recursive`    
**Desc**: Chooses the recursive brush<br />The -d flag Will apply in depth first order    
#### `/brush erode [radius]`
**Perm**: `worldedit.brush.erode`    
**Desc**: Chooses the erode brush    
#### `/brush scatter <pattern> [radius=5] [points=5] [distance=1] [-o]`
**Perm**: `worldedit.brush.scatter`    
**Desc**: Chooses the scatter brush.<br /> The -o flag will overlay the block    
#### `/brush ex [radius]`
**Perm**: `worldedit.brush.ex`    
**Desc**: Shortcut fire extinguisher brush    
#### `/brush gravity [radius] [-h]`
**Perm**: `worldedit.brush.gravity`    
**Desc**: This brush simulates the affect of gravity.<br />The -h flag makes it affect blocks starting at the world's max y, instead of the clicked block's y + radius.    
#### `/brush cylinder <block> [radius] [height] [-h]`
**Perm**: `worldedit.brush.cylinder`    
**Desc**: Chooses the cylinder brush.<br />The -h flag creates hollow cylinders instead.    
#### `/brush spline <pattern>`
**Perm**: `worldedit.brush.spline`    
**Desc**: Chooses the spline brush    
#### `/brush clipboard `
**Perm**: `worldedit.brush.clipboard`    
**Desc**: Chooses the clipboard brush.<br />The -a flag makes it not paste air.<br />Without the -p flag, the paste will appear centered at the target location. With the flag, then the paste will appear relative to where you had stood relative to the copied area when you copied it.    
#### `/brush sspl <pattern> [size] [tension] [bias] [continuity] [quality]`
**Perm**: `worldedit.brush.surfacespline`    
**Desc**: Chooses the surface spline brush    
#### `/brush shatter <pattern> [radius] [count]`
**Perm**: `worldedit.brush.shatter`    
**Desc**: Chooses the shatter brush    
#### `/brush line <pattern> [radius] [-h] [-s] [-f]`
**Perm**: `worldedit.brush.line`    
**Desc**: Chooses the line brush.<br />The -h flag creates only a shell<br />The -s flag selects the clicked point after drawing<br />The -f flag creates a flat line    
#### `/brush circle <pattern> [radius]`
**Perm**: `worldedit.brush.sphere`    
**Desc**: Chooses the circle brush.    
#### `/brush sphere <pattern> [radius] [-h]`
**Perm**: `worldedit.brush.sphere`    
**Desc**: Chooses the sphere brush.<br />The -h flag creates hollow spheres instead.    
#### `/brush splatter <pattern> [radius=5] [seeds=1] [recursion=5] [solid=true]`
**Perm**: `worldedit.brush.splatter`    
**Desc**: Chooses the Splatter brush.    
#### `/brush secondary [brush arguments]`
**Desc**: Set the left click brush    
#### `/brush primary [brush arguments]`
**Desc**: Set the right click brush    
#### `/brush scroll [none|clipboard|mask|pattern|range|size|visual|target]`
**Desc**: Toggle between different target modes    
#### `/brush blendball [radius]`
**Perm**: `worldedit.brush.blendball`    
**Desc**: Chooses the blend ball brush    
#### `/brush visualize [mode]`
**Desc**: Toggle between different visualization modes    
#### `/brush populateschematic <mask> <file|folder|url> [radius=30] [points=5] [-r]`
**Perm**: `worldedit.brush.populateschematic`    
**Desc**: Chooses the scatter schematic brush.<br />The -r flag will apply random rotation    
#### `/brush scmd <scatter-radius> <points> <cmd-radius=1> <cmd1;cmd2...>`
**Perm**: `worldedit.brush.scattercommand`    
**Desc**: Chooses the scatter command brush.    
#### `/brush butcher [radius] [-p] [-l] [-a] [-n] [-g] [-b] [-t] [-f] [-r]`
**Perm**: `worldedit.brush.butcher`    
**Desc**: Kills nearby mobs within the specified radius.<br />Flags:<br />  -p also kills pets.<br />  -n also kills NPCs.<br />  -g also kills Golems.<br />  -a also kills animals.<br />  -b also kills ambient mobs.<br />  -t also kills mobs with name tags.<br />  -f compounds all previous flags.<br />  -r also destroys armor stands.<br />  -l currently does nothing.    
#### `/brush flatten [radius] [file|#clipboard|null] [rotation] [yscale] [-h]`
**Perm**: `worldedit.brush.height`    
**Desc**: Flatten brush makes terrain flatter<br />The -r flag enables random off-axis rotation<br />The -l flag will work on snow layers    
#### `/brush cliff [radius] [file|#clipboard|null] [rotation] [yscale] [-h]`
**Perm**: `worldedit.brush.height`    
**Desc**: This brush flattens terrain and creates cliffs.<br />The -r flag enables random off-axis rotation<br />The -l flag will work on snow layers    

---

### **Anvil Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/boydti/fawe/command/AnvilCommands.java)

---

#### `/anvil replace [from-block] <to-block>`
**Perm**: `worldedit.anvil.replace`    
**Desc**: Replace all blocks in the selection with another    
#### `/anvil replaceall <folder> [from-block] <to-block> [-d]`
**Perm**: `worldedit.anvil.replaceall`    
**Desc**: Replace all blocks in the selection with another    
#### `/anvil copy `
**Perm**: `worldedit.anvil.copychunks`    
**Desc**: Lazily copy chunks to your anvil clipboard    
#### `/anvil distr `
**Perm**: `worldedit.anvil.distr`    
**Desc**: Replace all blocks in the selection with another    
#### `/anvil paste  [-c]`
**Perm**: `worldedit.anvil.pastechunks`    
**Desc**: Paste the chunks from your anvil clipboard.<br />The -c will align the paste to the chunks.    
#### `/anvil removelayers <id>`
**Perm**: `worldedit.anvil.removelayer`    
**Desc**: Remove if all the selected layers in a chunk match the provided id    
#### `/anvil countall <folder> [hasSky] <id> [-d]`
**Perm**: `worldedit.anvil.countallstone`    
**Desc**: Count all blocks in a world    
#### `/anvil deleteallold <folder> <age-ticks> [file-age=60000]`
**Perm**: `worldedit.anvil.deleteallold`    
**Desc**: Delete all chunks which haven't been occupied for `age-ticks` and have been accessed since `file-age` (ms) after creation    
#### `/anvil replaceallpattern <folder> [from-block] <to-pattern> [-d] [-m]`
**Perm**: `worldedit.anvil.replaceall`    
**Desc**: Replace all blocks in the selection with another    

---

### **Super Pickaxe Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/SuperPickaxeCommands.java)

---

#### `/sp recur <radius>`
**Perm**: `worldedit.superpickaxe.recursive`    
**Desc**: Enable the recursive super pickaxe pickaxe mode    
#### `/sp area <radius>`
**Perm**: `worldedit.superpickaxe.area`    
**Desc**: Enable the area super pickaxe pickaxe mode    
#### `/sp single `
**Perm**: `worldedit.superpickaxe`    
**Desc**: Enable the single block super pickaxe mode    

---

### **Navigation Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/NavigationCommands.java)

---

#### `/ceil [clearance] [-f] [-g]`
**Perm**: `worldedit.navigation.ceiling`    
**Desc**: Go to the celing    
#### `/descend [# of floors]`
**Perm**: `worldedit.navigation.descend`    
**Desc**: Go down a floor    
#### `/jumpto [world,x,y,z]`
**Perm**: `worldedit.navigation.jumpto.command`    
**Desc**: Teleport to a location    
#### `/ascend [# of levels]`
**Perm**: `worldedit.navigation.ascend`    
**Desc**: Go up a floor    
#### `/up <block> [-f] [-g]`
**Perm**: `worldedit.navigation.up`    
**Desc**: Go upwards some distance    
#### `/unstuck `
**Perm**: `worldedit.navigation.unstuck`    
**Desc**: Escape from being stuck inside a block    
#### `/thru `
**Perm**: `worldedit.navigation.thru.command`    
**Desc**: Passthrough walls    

---

### **Snapshot Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/SnapshotCommands.java)

---

#### `/list [num]`
**Perm**: `worldedit.snapshots.list`    
**Desc**: List snapshots    
#### `/after <date>`
**Perm**: `worldedit.snapshots.restore`    
**Desc**: Choose the nearest snapshot after a date    
#### `/before <date>`
**Perm**: `worldedit.snapshots.restore`    
**Desc**: Choose the nearest snapshot before a date    
#### `/sel <index>`
**Perm**: `worldedit.snapshots.restore`    
**Desc**: Choose the snapshot based on the list id    
#### `/use <snapshot>`
**Perm**: `worldedit.snapshots.restore`    
**Desc**: Choose a snapshot to use    

---

### **Snapshot Util Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/SnapshotUtilCommands.java)

---

#### `/restore [snapshot]`
**Perm**: `worldedit.snapshots.restore`    
**Desc**: Restore the selection from a snapshot    

---

### **Scripting Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/ScriptingCommands.java)

---

#### `/cs <filename> [args...]`
**Perm**: `worldedit.scripting.execute`    
**Desc**: Execute a CraftScript    
#### `/.s [args...]`
**Perm**: `worldedit.scripting.execute`    
**Desc**: Execute last CraftScript    

---

### **Chunk Commands** [`✎`](https://github.com/boy0001/FastAsyncWorldedit/edit/master/core/src/main/java/com/sk89q/worldedit/command/ChunkCommands.java)

---

#### `/chunkinfo `
**Perm**: `worldedit.chunkinfo`    
**Desc**: Get information about the chunk that you are inside    
#### `/listchunks `
**Perm**: `worldedit.listchunks`    
**Desc**: List chunks that your selection includes    
#### `/delchunks `
**Perm**: `worldedit.delchunks`    
**Desc**: Delete chunks that your selection includes    

---

