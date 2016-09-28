# Patterns
Patterns are used in various commands when changing blocks. e.g. `//set <pattern>`

Learn more about the block data format supported by WorldEdit here:
http://wiki.sk89q.com/wiki/WorldEdit/Block_data_syntax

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

#### Relative `#relative:<pattern>`
Aliases: `#~`, `#r`, `#rel`    
Example: `#relative:#clipboard`    
Explanation: The clipboard pattern is offset relative to where you click

#### No axis `#!x:<pattern>`, `#!y:<pattern>`, `#!z:<pattern>`
Desc: The pattern will not be provided with some coordinate information    
Aliases: `#nx`, `#ny`, `#nz`, `#nox`, `#noy`, `#noz`    
Example: `#!x:#!z:#~:#l3d:<pattern list> 5`    
Explanation: Will linearly apply the pattern along the y-axis    
Example2: `/br sphere #!x:#!z:#~:#l3d:121,24,5:2,100:11,5,99:14,3:1,5:1,88,159:7,5:5,159:15 5`, `/mask %20 !0`    
Explanation 2: A gradient brush with a given set of block ids

#### Linear list `#linear:<pattern list>`
Aliases: `#l`    
Example: `#l:stone,wood,bedrock`    
Explanation: Each block change will use the next item in the list

#### Linear 3D list `#linear3d:<pattern list>`
Aliases: `#l3d`    
Example: `#l:stone,wood,bedrock`    
Explanation: Uses the x,y,z coordinate to pick the next block from the list
