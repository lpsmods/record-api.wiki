## Parameters
```
id = The custom id for the item
record - The root tag for all records
 ├ power_level (int) - The redstone power level when placed in a jukebox. *Currently does not work*
 └ command: (str) - The playsound command to run
```

## Example
```mcfunction
give @s music_disc_11{
   id: "test:music_disc_5",
   record: {
      power_level: 5,
      command: "execute as @e[tag=Jukebox,limit=1,sort=nearest] at @s run playsound example:music_disc.5 record @a ~ ~ ~ 4 1 0"
   },
   HideFlags:32,
   CustomModelData:15,
   display: {
      Name: '{"translate":"item.example.music_disc_5", "italic": false}',
      Lore: [
         '{"translate":"item.example.music_disc_5.desc", "color": "gray", "italic": false}'
      ]
   }
}
```