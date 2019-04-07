Style guide for the text files

## Locations
```
location <name>
	level <min> <max>
	type <location type>
	map <x> <y>
		<map>
	room
		...
```

* `location <name>`: The keyword `location` indicates to the Library that it is now creating a new location. Any words that follow `location` will be that location's name. You must leave an empty line at the end of a location's definition in order for the Library class to recognize that it is done creating the location.
* `level <min> <max>`: This indicates the min and max level of the NPCs that can spawn inside this location. The location will randomly assign a level to its NPCs that is between these two numbers, inclusive.
* `type <location type>`: When viewing the world map, this will give the player more information about the location. Location types may include "Dangerous" or "Town" to indicate to the player that this location includes combat or vendors respectively.
* `map <x> <y>`: This indicates to the Library class that it is now creating a 2D array that will act as the room map for this location. The x length (width) and y length (height) of the map must be listed so that the Library class can create a properly sized 2D array and read the proper number of lines.
* `<map>`: Is a representation of the 2D array that the Library class will read after seeing the map keyword. The following is an example of a map. Only the `o` character is used to indicated that this is a room. All other characters are ignored.
```
oooo.
.o.oo
oo.o.
.o.o.
..oo.
```
* `room`: Indicates to the Library class that it is now creating a room to be placed inside the location it is defined under. The end of every room definition must have an empty line in order to indicate to the Library class that it is done creating a new room. (This means that if the `location` definition ends in a room, there must be at least two empty lines, one to end reading the room and one to finish reading the location.)

## Rooms

Rooms are part of the location definition.
```
	room
		coord <x> <y>
		start
		exit
		npc <name>
		event <name>
		item <name>
		travel <direction>
```
* `coord <x> <y>`: This indicates the coordinates of this room in the 2D array (meaning it starts at (0,0)). Every room MUST define its coordinates.
* `start`: Present if this is the room that the player will start in. If multiple rooms are listed as the starting location, then only the last room will be counted.
* `exit`: Present if this is a room that the player can exit from. 
* `(npc || event || item) <name>`: Adds an NPC, event, or item to this room. The name given must be the exact name of the NPC, event, or item.
* `travel <direction>`: Overrides the room map's understanding of where the player can travel from. 

## NPCs (WIP)

## Items (WIP)

## Events (WIP)