Record API introduces a way to easily make your disc drop from a creeper that has been killed by a skeleton shooting a bow and arrow.

## Give Function
Add the following line inside your give function. Note that your function must contain a /loot command to drop your music disc as an item.
```mcfunction
scoreboard players add #total creeper_drop_music_disc 1
```
Example
```mcfunction
# Handles the discs dropping from a creeper
scoreboard players add #total creeper_drop_music_disc 1

# Spawns the disc from loot_tables
loot spawn ~ ~ ~ loot example:item/music_disc_5
```

## Function Tag
Add your give function from above to a tag/functions file.
Location
```
<datapack>/data/record/tags/functions/creeper.json
```
Example
```json
{
   "replace": false,
   "values": [
     "example:music_disc_5"
   ]
}
```