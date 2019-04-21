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
* `type <location type>`: When viewing the world map, this will give the player more information about the location. Location types may include "Dangerous" or "Town" to indicate to the player that this location includes combat or vendors respectively. The location type must be within the LocationType enumeration.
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
		short <description>
		long <description>
```
* `coord <x> <y>`: This indicates the coordinates of this room in the 2D array (meaning it starts at (0,0)). Every room MUST define its coordinates.
* `start`: Present if this is the room that the player will start in. If multiple rooms are listed as the starting location, then only the last room will be counted.
* `exit`: Present if this is a room that the player can exit from. 
* `(npc || event || item) <name>`: Adds an NPC, event, or item to this room. The name given must be the exact name of the NPC, event, or item. To add multiple NPCs, events, or items, simply add more lines. e.g.
```
room
	npc Jaguar
	npc Monkey
```
* `travel <direction>`: Overrides the room map's understanding of where the player can travel from. Direction can be north, south, east, or west, and multiple travel directions can be specified.

## NPCs

```
npc <name>
	type <type>
	health <health>
	attack <low> <high>
	loot <chance> <quantity> | <item name>
	inventory <chance> <quantity> | <item name>
	part <name>
	weakness <name>
	short <description>
	long <description>
```

* `npc <name>`: The name of this NPC, and the indicator that an NPC is being created.
* `type <type>`: This monster's type. The type must be within the NPCType enumeration.
* `health <health>`: How much damage this NPC can take before it dies.
* `attack <low> <high>`: The attack modifier of this NPC. A random number is picked between these two values, and is then multiplied by the NPC's level to determine its attack damage.
* `loot <chance> <quantity> <item name>`: An item that can possibly drop when this NPC dies. The chance is a number from 0 to 100 representing the chance for this item to drop. The quantity is the maximum number of items that can be dropped. For any quantity greater than one, the weight is rolled individually for each chance to drop. For example, `loot 50 4 "monkey paw"` would roll a random number generator 4 times with a 50% chance of each one being a success to drop a monkey paw.
* `inventory <chance> <quantity> <item name>`: An item that can be found in this Vendor's inventory for sale, following the same mechanics as `loot`.
* `part <name>`: A body part of this enemy that can be attacked.
* `weakness <name>`: The body part of this enemy that does increased damage.
* `(short || long) <description>`: The short or long description of this room. 

## Items

```
<item type> <name>
	type <type>
	rarity <rarity>
	weight <weight>
	worth <worth>
	short <description>
	long <description>
	(stat) <change>
```

* `<item type> <name>`: The subclass and name of this item, and the indicator that an item is being created. Item subclasses include `item`, `consumable`, and `equipment`
* `type <type>`: The type of this item. Must be part of the ItemType enumeration.
* `rarity <rarity>`: The rarity type of this item. Must be part of the ItemRarity enumeration.
* `weight <weight>`: How much this item weighs.
* `worth <worth>`: How much currency this item is worth.
* `(short || long) <description>`: The short or long description of this item.
* `(stat) <change>`: Used only for consumables and equipment, not basic items. See below.

### Consumables only
* `(stat)` may include: health (effects current health), score, level, currency, intellect, dexterity, and strength.

### Equipment only
* `(stat)` may include: health (effects base health), intellect, dexterity, strength, and quality (effects how good this equipment is).

## Events (WIP)

```
event <name>
```