# Patterns
Patterns are used in various commands when changing blocks. e.g. `//set <pattern>`

Learn more about the block data format supported by WorldEdit here:
http://wiki.sk89q.com/wiki/WorldEdit/Block_data_syntax

Note: You can use quotes if you need to nest a pattern.

## List of Patterns
#### Simple patterns
`#clipboard` Use the blocks in your clipboard as the pattern (alias `#copy`)  
`#existing` Use the block that is already there (alias `#*`)    

#### Block pattern `<block>`
Example: `stone`        
Explanation: Uses stone for the pattern

#### Pattern list `<pattern-1>,<pattern-2>`
Example: `stone,wood,bedrock`    
Example2: `80%stone,10%wood,10%#clipboard`    
Explanation: Mix several patterns together

#### Full copy `#fullcopy[:<folder|file|url>[:<rotate=true|false>]]`    
Example `#fullcopy`    
Explanation: Places your full clipboard at each block
Example `#fullcopy:trees/spruce:true`    
Explanation: Places a random rotated schematic from `trees/spruce` at each block.

#### Id/Data `#id:<pattern>` and `#data:<pattern>`
Example: `//replace 53 #id:57`    
Explanation: Replace all wooden stairs with cobble and not modifying block data

#### Relative `#relative:<pattern>`
Aliases: `#~`, `#r`, `#rel`    
Example: `#relative:#clipboard`    
Explanation: The clipboard pattern is offset relative to where you click

#### Biome `#biome:<biome name or id>`    
Example: `#biome:jungle`       
Explanation: Used to set a biome   

#### No axis `#!x:<pattern>`, `#!y:<pattern>`, `#!z:<pattern>`
Desc: The pattern will not be provided with some coordinate information    
Aliases: `#nx`, `#ny`, `#nz`, `#nox`, `#noy`, `#noz`    
Example: `#!x:#!z:#~:#l3d:"<pattern list>" 5`    
Explanation: Will linearly apply the pattern along the y-axis    
Example2: `/br sphere #!x:#!z:#~:#l3d:"121,24,5:2,100:11,5,99:14,3:1,5:1,88,159:7,5:5,159:15" 5`, `/mask %20 !0`    
Explanation 2: A gradient brush with a given set of block ids

#### Linear list `#linear:"<pattern list>"`
Aliases: `#l`    
Example: `#l:"stone,wood,bedrock"`    
Explanation: Each block change will use the next item in the list

#### Linear 3D list `#linear3d:"<pattern list>"`
Aliases: `#l3d`    
Example: `#l3d:"stone,wood,bedrock"`    
Explanation: Uses the x,y,z coordinate to pick the next block from the list

#### Offset pattern `#offset:<x>:<y>:<z>:<pattern>`
Example: `#~:#offset:0:5:0:#clipboard`    
Explanation: Offset the relative clipboard pattern by 5y

#### Spread `#spread:<x>:<y>:<z>:<pattern>`
Example: `#spread:5:0:5:#existing`    
Explanation: Horizontally spread existing blocks by 5      
Also: `#solidspread` to mask to solid blocks     

#### Surface Spread `#surfacespread:<distance>:<pattern>`   
Example: `#surfacespread:5:#existing`    
Explanation: Spread blocks on the surface by 5 blocks     

#### Masked Pattern `#mask:<mask>:<primary>:<secondary>`
Example: `#mask:!0:"#spread:5:0:5:#existing":#existing`    
Explanation: Try spreading, if the block is air, use the existing block (i.e. do nothing).

#### Expression Pattern `=<expression>`
Example: `=16`    
Description: Stone, as the combined id is `(id << 4) + data`    
More: http://wiki.sk89q.com/wiki/WorldEdit/Expression_syntax