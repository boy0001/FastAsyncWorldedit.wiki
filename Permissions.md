For normal WorldEdit perms: http://wiki.sk89q.com/wiki/WorldEdit/Permissions
# Permissions:
### Admin permissions:
 - `fawe.admin` (allow bypassing through `/wea` command)
 - `fawe.bypass` (automatically bypass worldedit restrictions)
 - `fawe.fixlighting` (access to `//fixlighting`)
 - `fawe.stream` (Access to `//stream`)
 - `worldedit.fast` (Access to `//fast`)
 - `fawe.rollback` (Access to `//rb`)
 - `fawe.rollback.deep` (Unrestricted rollback lookups)
 - `fawe.rollback.perform` (Allows performing a rollback after doing a lookup)

### User permissions:
 - `fawe.limit.<limitgroup>` (Grants the user the specific group of limits.)
 - `fawe.worldeditregion` (Access to `//wrg` command)
 - `worldedit.clipboard.lazycopy` (Access to //lazycopy)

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