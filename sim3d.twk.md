# Contents
For the most part, this twk file is the top twk file which contains the class definitions and central container for all of the other twks. However, due to errors with the included Tweak.exe, the actual entries for Missions are contained within this file instead of a dedicated twk file. For the purposes of this page, we will only be looking at the Mission entries. Each Mission has its own set of Labels.

# General Mission Labels
## Max Easy
### Range
0-10
### Type
Integer
### Description
Affects the number of missions which can be spawned when first entering a city. Does not include the "invisible non-missions" of the UFO and speeders. A value of zero will prevent any missions from spawning for the first several minutes.

## Easy Interval (secs)
### Range
100-1000
### Type
Floating Point
### Description
Affects the rate at which missions are spawned. Does not include the "invisible non-missions" of the UFO and speeders.

## Interval Adj
### Range
0-2
### Type
Floating Point
### Description
Effect is currently unknown, but likely interacts with [Max Easy](#Max-Easy) and [Easy Interval (secs)](Easy-Interval-secs)

## UFO Money
### Range
0-2000
### Type
Integer
### Description
The amount of money awarded for shooting down a UFO with the Apache helicopter.

## UFO Points
### Range
0-2000
### Type
Integer
### Description
The amount of points awarded for shooting down a UFO with the Apache helicopter.

# Riot Mission Labels
## Riot End Money
### Range
0-2000
### Type
Integer
### Description
The amount of money awarded for successfully dispersing a riot.

## Riot End Points
### Range
0-2000
### Type
Integer
### Description
The amount of points awarded for successfully dispersing a riot.

## End Money Penalty
### Range
0-1000
### Type
Integer
### Description
Effect is currently unknown.

## End Points Penalty
### Range
0-1000
### Type
Integer
### Description
Effect is currently unknown.

## Riot Timer (secs)
### Range
0-1000
### Type
Floating Point
### Description
Effect is currently unknown.

# Rescue Mission Labels
## Resc End Money(pp)
### Range
0-2000
### Type
Innteger
### Description
Money rewarded for successfully completing a rescue mission. Money awarded per person saved.

## Resc End Points(pp)
### Range
0-2000
### Type
Integer
### Description
Points rewarded for successfully completing a rescue mission. Points awarded per person saved.

## Resc Inc Money
### Range
0-2000
### Type
Integer
### Description
Money given when person enters the helicopter or rescue harness.

# Transport Mission Labels
## End Money(pp)
### Range
0-200
### Type
Integer
### Description
Money rewarded for successfully completing a transport mission. Money awarded per person transported.

## End Points(pp)
### Range
0-200
### Type
Integer
### Description
Points rewarded for successfully completing a transport mission. Points awarded per person transported.

## Inc Trans (pp$)
### Range
0-100
### Type
Integer
### Description
Money given when person exits the helicopter.

## Inc Pickup (pp$)
### Range
0-100
### Type
Integer
### Description
Money given when person enters the helicopter.

# Medical Evacuation Mission Labels
## Med End Money(pp)
### Range
0-2000
### Type
Integer
### Description
Money rewarded for successfully completing a medical evacuation mission. Money awarded per person saved.

## Med End Points(pp)
### Range
0-2000
### Type
Integer
### Description
Points rewarded for successfully completing a medical evacuation mission. Points awarded per person saved.

## Inc Medevac (pp$)
### Range
0-100
### Type
Integer
### Description
Money given when injured person enters the helicopter.

# Fire Mission Labels
## End Money(*size)
### Range
0-2000
### Type
Integer
### Description
Money rewarded for successfully completing a fire mission. Money is multiplied by the fire's size.

## End Points(*size)
### Range
0-2000
### Type
Integer
### Description
Points rewarded for successfully completing a fire mission. Points are multiplied by the fire's size.

## End Money Penalty
### Range
0-1000
### Type
Integer
### Description
Money penalized for failing to end a fire mission before it times out.

## End Points Penalty
### Range
0-1000
### Type
Integer
### Description
Points penalized for failing to end a fire mission before it times out.

## Plane Crash($)
### Range
0-2000
### Type
Integer
### Description
Money rewarded for successfully completing a plane crash fire mission.

## Plane Crash(pts)
### Range
0-2000
### Type
Integer
### Description
Points rewarded for successfully completing a plane crash fire mission.

## Train Crash($)
### Range
0-2000
### Type
Integer
### Description
Money rewarded for successfully completing a train crash fire mission.

## Train Crash(pts)
### Range
0-2000
### Type
Integer
### Description
Points rewarded for successfully completing a train crash fire mission.

## Car Fire($)
### Range
0-2000
### Type
Integer
### Description
Money rewarded for successfully completing a car fire fire mission.

## Car Fire(pts)
### Range
0-2000
### Type
Integer
### Description
Points rewarded for successfully completing  a car fire fire mission.

## Debris Fire($)
### Range
0-2000
### Type
Integer
### Description
Money rewarded for successfully completing a debris fire fire mission.

## Debris Fire(pts)
### Range
0-2000
### Type
Integer
### Description
Points rewarded for successfully completing a debris fire fire mission.

## Flame ($)
### Range
0-2000
### Type
Integer
### Description
Money given for dousing a flame. Includes flames unrelated to fire missions.

## Flame(neg pts)
### Range
0-200
### Type
Integer
### Description
Points penalized for having a new flame spawn from an existing fire.

## Bldg Dest(neg pts)
### Range
0-200
### Type
Integer
### Description
Points penalized for having a building become destroyed by a fire.

## Bldg Saved($)
### Range
0-200
### Type
Integer
### Description
Points given for completely dousing a building. Includes building fires unrelated to fire missions.

## New Debris(neg pts)
### Range
0-100
### Type
Integer
### Description
Points penalized for having new debris to spawn from an existing fire.

## Debris Doused($)
### Range
0-100
### Type
Integer
### Description
Money given for completely dousing a debris. Includes debris unrelated to debris fire fire missions

## Car Doused($)
### Range
0-100
### Type
Integer
### Description
Money given for completely dousing a car. Includes car fires unrelated to car fire fire missions.

## Car Burned(neg points)
### Range
0-100
### Type
Integer
### Description
Points penalized for having a car become burnt. Includes cars unrelated to car fire fire missions.

# Criminal Mission Labels
## End Money
### Range
0-2000
### Type
Integer
### Description
Money rewarded for successfully completing a criminal mission.

## End Points
### Range
0-2000
### Type
Integer
### Description
Points rewarded for successfully completing a criminal mission.

# Speeder Mission Labels
## End Money
### Range
0-2000
### Type
Integer
### Description
Money rewarded for successfully completing a speeder mission.

## End Points
### Range
0-20000
### Type
Integer
### Description
Points rewarded for successfully completing a speeder mission.

## Incmtl Points
### Range
0-20
### Type
Integer
### Description
Points given when causing a speeder to stop.

# Traffic Mission Labels
## End Jam Money
### Range
0-1000
### Type
Integer
### Description
Money rewarded for successfully completing a traffic jam mission.

## End Jam Points
### Range
0-500
### Type
Integer
### Description
Points rewarded for successfully completing a traffic jam mission.

## Jam Timer (secs)
### Range
0-500
### Type
Floating Point
### Description
Effect is currently unknown.