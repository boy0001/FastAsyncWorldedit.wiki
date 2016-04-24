For normal WorldEdit commands: http://wiki.sk89q.com/wiki/WorldEdit/Reference
### Reload Plugin / Config:
To reload FAWE use the command:  **/fawe** 

### WorldEdit bypass:
As an admin to bypass area restrictions you can use "**/wea**".
This will also bypass the entity and blockstate limiter.

##### Permissions
 - `fawe.admin` - Access to the command
 - `fawe.bypass` To always have bypass enabled

### Fastmode:
As an admin you can use "**//fast**"
It will bypass block logging, history, masking and low memory restrictions.
Removing this overhead reduces memory usage, improves speed and is useful when doing large edits.

##### Permission
 - `worldedit.fast`

### Rollback
Perform lookups and execute rollbacks using the edits saved to disk. 

Syntax:
> `//rb info u:<user> r:<radius> t:<time>` (at least one argument is required)

Example
> `//rb info r:30 u:Empire92 t:3d5h`

Performing a rollback is done after a lookup using
> //rb undo`

![](http://i.imgur.com/WAX8XU8.png)

##### Permissions
 - `fawe.rollback`
 - `fawe.rollback.deep`
 - `fawe.rollback.perform`

### Edit cancellation
Usage `//cancel`
This will cancel your current edit
##### Permission
 - `fawe.cancel`

### Schematic streaming:
Usage: "**//stream <file>**"
This will bypass area restrictions, clipboard, block logging blockstate/entity limits. Blocks will be placed directly into the world.

##### Permission
 - fawe.stream

### Fix lighting:
To fix the lighting in an area use "**//fixlighting**"
This is an admin command and bypasses area restrictions

##### Permission
 - fawe.fixlighting

### Region select:
This will select your current WorldEdit region: "**//wrg**". Useful if e.g. you want to select the plot you are in.
##### Permission
 - fawe.worldeditregion