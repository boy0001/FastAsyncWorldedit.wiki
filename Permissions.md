### For normal WorldEdit perms: http://wiki.sk89q.com/wiki/WorldEdit/Permissions
### For command related permissions: https://github.com/boy0001/FastAsyncWorldedit/wiki/Commands
# Permissions:
### Admin permissions:
 - `fawe.admin` (allow bypassing through `/wea` command)
 - `fawe.bypass` (automatically bypass worldedit restrictions)

### User permissions:
 - `fawe.limit.<limitgroup>` (Grants the user the specific group of limits.)
 - `fawe.worldeditregion` (Access to `//wrg` command)
 - [`fawe.permpack.basic`](https://github.com/boy0001/FastAsyncWorldedit/blob/master/bukkit/src/main/resources/plugin.yml#L29) (A bunch of worldedit perms which are okay to use on a creative server)

### Region permissions:
>FAWE by default is restricted to regions, this is useful for servers wanting to give ordinary players access to WorldEdit.  To enable region restrictions, set config setting `region-restrictions` true, and give players the appropriate region permission.  If you want an admin to be able to WorldEdit anywhere using `//wea` command, give them the `fawe.admin` permission.

 - `fawe.factions`
 - `fawe.plotsquared`
 - `fawe.plotsquared.member` - Allows members (`/plot add`) to WorldEdit
 - `fawe.griefprevention`
 - `fawe.plotme`
 - `fawe.preciousstones`
 - `fawe.residence`
 - `fawe.towny`
 - `fawe.towny.*`
 - `fawe.worldguard`
 - `fawe.worldguard.member`

### Extended WorldEdit permissions:
 - `worldedit.schematic.load.other` (allow loading of schematics in the main schematics folder via ../ when per-player-schematics are enabled)
 - `worldedit.schematic.save.other` (allow asving of schematics in the main schematics folder via ../ when per-player-schematics are enabled)