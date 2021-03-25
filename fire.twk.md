# Contents
This file contains the remaining fire settings that aren't covered in the sim3d.twk.

# Fire Parameters Labels
## Douse Points
### Range
10-128
### Type
Floating Point
### Description
Effect is currently unknown.

## Douse Mult
### Range
1-100
### Type
Integer
### Description
Effect is currently unknown.

## TimeToLive (secs)
### Range
80-1000
### Type
Floating Point
### Description
Affects the length of time before burning out and destroying source objects. Is not an exact measure of time.

## SpreadInterval (secs)
### Range
18-100
### Type
Floating Point
### Description
How often a fire tries to spread. Only building fires seem capable of spreading, and fires made from spreads do not seem capable of spreading further.

## SpreadProb
### Range
40-1024
### Type
Integer
### Description
Chance limiter for fire trying to spread. Lower numbers make spreading more likely. Only building fires seem capable of spreading, and fires made from spreads do not seem capable of spreading further.

## Fire Radius
### Range
30-256
### Type
Floating Point
### Description
Horizontal size of the fire. Affects the horizontal distance from the center of the fire from which you can hit it with water and begin to take damage. Does not influence how high fire can reach, see [Min Fire Alt](https://github.com/Yossitaru/SimCopterRandomizer/wiki/heli.twk#min-fire-alt) and [Max Fire Alt](https://github.com/Yossitaru/SimCopterRandomizer/wiki/heli.twk#max-fire-alt). This does not affect the visual aspects of fire.