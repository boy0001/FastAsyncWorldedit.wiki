# `FastAsyncWorldEdit`
 
 - [**`> Installation guide <`**](https://github.com/boy0001/FastAsyncWorldedit/releases)
 - [**`> Chat with us on #IntellectualCrafters <`**](http://webchat.esper.net/?nick=&channels=IntellectualCrafters&fg_color=000&fg_sec_color=000&bg_color=FFF)
 - [**`> Find the source on GitHub <`**](https://github.com/boy0001/FastAsyncWorldedit)
 -  `Development builds of this project can be acquired at the provided continuous integration server. 
These builds have not been approved by the BukkitDev staff. Use them at your own risk. `
 - [**`> Get the latest build from Jenkins <`**](http://ci.athion.net/job/FastAsyncWorldEdit/)

## Overview:
> FAWE is an addon for WorldEdit that drastically improves its performance and adds a lot of new functionality by replacing most of the core classes.   

## Features:
 - Incredibly fast, lag free and uses minimal memory
 - Support for protection plugins (see below)
 - Advanced per player limits and inventory settings
 - All commands and messages are [`translatable`](https://gist.github.com/boy0001/1b9aaa07b6e546721faa7307d4dd846b)
 - No setup web integration: [`http://empcraft.com/fawe`](http://empcraft.com/fawe)
 - Adds commands to [`change blocks in entire worlds`](https://github.com/boy0001/FastAsyncWorldedit/wiki/Commands#anvil-commands)
 - Fast built in [`logging and rollback`](https://github.com/boy0001/FastAsyncWorldedit/wiki/Commands#history-commands) (see below)
 - Instant copying of arbitrary size: `//lazycopy`
 - Adds a lot of powerful new [`brushes and tools`](https://github.com/boy0001/FastAsyncWorldedit/wiki/Commands#brushestools)
 - Adds a lot more [`mask`](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit---FAWE-mask-list) functionality
 - Adds a lot more [`pattern`](https://github.com/boy0001/FastAsyncWorldedit/wiki/WorldEdit-and-FAWE-patterns) functionality
 - Adds edit [`transforms`](https://github.com/boy0001/FastAsyncWorldedit/wiki/Transforms)
 - Supports new file formats (Structure block, PNG, BD)
 - Adds commands for fixing or changing [`lighting`](https://github.com/boy0001/FastAsyncWorldedit/wiki/Commands#region-commands)
 - Allows WorldEdit to be used from console: `//jumpto world,0,0,0`
 - Fixes bugs in WorldEdit such as block rotation, pasting entities, etc.
 - Can load corrupt schematic files
 - Unlimited undo/redo with history/clipboard on disk

## Supported platforms
> PC: SP/MP, MCPE: MP

 - CraftBukkit
 - Spigot
 - Paper
 - Thermos
 - Forge
 - Sponge
 - Nukkit

## For developers: [See here](https://github.com/boy0001/FastAsyncWorldedit/wiki/API)
> Async world manipulation, loading, lighting + examples.

## Region restrictions:
> The following plugins are supported:

 - WorldGuard
 - Towny
 - GriefPrevention
 - PreciousStones
 - Factions (mcore, uuid, one)
 - Residence
 - Regios
 - PlotSquared
 - PlotMe

> Disable in the config, or bypass with `/wea` or `fawe.bypass`

## Logging and Rollback
> Enable `use-disk` and `use-database` in the `config.yml` to use the in built FAWE logging/rollback. Alternatively, the following third party plugins are supported with [BlocksHub](https://www.spigotmc.org/resources/blockshub.331/) installed.

 - CoreProtect
 - LogBlock
 - Prism
 - HawkEye

> It is safe to give normal players access to FAWE rollback. To bypass logging use `//fast`

## Metrics
[![IMAGE ALT TEXT](http://i.mcstats.org/FastAsyncWorldEdit/Global+Statistics.borderless.png)](http://www.mcstats.org/plugin/FastAsyncWorldEdit)