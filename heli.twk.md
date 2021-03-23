# Contents
This file contains the individual settings for each of the nine helicopters and the three shared sets of settings for landing, Bambi bucket/rescue harness/water cannon, and damage related settings.

# Helicopter Labels
## MaxBank (10 = 1 deg)
### Range
10-800
### Type
Floating Point
### Description
Affects the degree at which the helicopter tilts when turning left and right. [Max YawRate](#Max-YawRate) handles max speed independently. Default affected keys are Left Arrow and Right Arrow.

## MaxSlide (10 = 1 deg)
### Range
10-800
### Type
Floating Point
### Description
Affects the degree at which the helicopter tilts when sliding left and right. Also affects max speed when using these maneuvers. Default affected keys are S and A.

## MaxPitch (10 = 1 deg)
### Range
10-800
### Type
Floating Point
### Description
Affects the degree at which the helicopter tilts when moving forwards and backwards. Also affects max speed when using these maneuvers. Default affected keys are Up Arrow, X, Down Arrow and Z.

## PitchRate
### Range
10-800
### Type
Floating Point
### Description
Effect is currently unknown.

## YawRate
### Range
10-800
### Type
Floating Point
### Description
Affects the speed at which the helicopter reaches the [Max YawRate](#Max-YawRate) value while holding the turn left and turn right keys. [MaxBank (10 = 1 deg)](#MaxBank-10--1-deg) handles tilt angles independently. The rate at which the helicopter returns to zero turn speed when not holding the turn left or turn right keys is unaffected.

## RollRate
### Range
10-800
### Type
Floating Point
### Description
Effect is currently unknown.

## SlideRate
### Range
10-800
### Type
Floating Point
### Description
Affects the rate at which the helicopter reaches the [MaxSlide](#MaxSlide) value while holding the slide left and slide right keys. Rate at which the helicopter returns to zero slide and and speed when not holding the slide left or slide right keys is unaffected.

## ClimbRate
### Range
0-50
### Type
Floating Point
### Description
Affects the speed at which the helicopter gains altitude while holding the increase altitude key. Does not affect the amount of time needed to hold the key to start the helicopter's engine. Default affected keys are Q and Number Pad +.

## Max Load
### Range
10-20000
### Type
Integer
### Description
Affects the amount of water that can be carried by the Bambi bucket.

## Max YawRate
### Range
10-900
### Type
Floating Point
### Description
Affects the max speed of the helicopter when turning left and turning right. [MaxBank](#MaxBank-10--1-deg) handles the helicopter's lean angle independently. Default affected keys are Left Arrow and Right Arrow.

## Fuel Rate(gal/hr)
### Range
0-2000
### Type
Floating Point
### Description
The amount of fuel used per hour in real time. Divide [Fuel (gals)](#Fuel-gals) to get the number of hours it will take to go from 100% full tank to 0%.

## New Cost ($)
### Range
0-100000
### Type
Integer
### Description
Amount of money required to purchase this helicopter. Also maximum sale price, affected by [Depreciate ($/sec)](#Depreciate-$sec). This value is reset when selling a helicopter or advancing to a new city in Career Mode.

## Max Damage
### Range
0-5000
### Type
Integer
### Description
The maximum amount of damage the helicopter can take before being destroyed. Divide this by [Collision Subtract Val](#Collision-Subtract-Val) to know how many collisions a helicopter can take before being destroyed. While 0 is a valid value, it should never be set to zero since the game will crash upon entering a helicopter with a 0 Max Damage.

## Fuel (gals)
### Range
0-500
### Type
Floating Point
### Description
The maximum amount of fuel the helicopter can hold. Divide by [Fuel Rate(gal/hr)](#Fuel-Rategalhr) to get thee number of hours in real time that it will take to go from 100% fuel to 0%. Since in game refueling is done with only whole integers, non integer fuel values cannot be refueled to 100% and values less than 1 can not be refueled at all.

## Repair Rate ($/damage)
### Range
0-10
### Type
Floating Point
### Description
Amount of money required to repair one point of damage, rounded up to the nearest integer. Affected by [Repair Dist. Val](#Repair-Dist.-Val) when repairing away from the hangar with Control+C.

## Fuel Cost ($/gal)
### Range
0-10
### Type
Floating Point
### Description
Amount of money required to refill 1 gallon of fuel, rounded up to the nearest integer. Affected by [Fuel Dist. Val](#Fuel-Dist.-Val) when refueling away from the hangar with Control+C.

# Helicopter Landing Values
## Pitch (10 = 1 deg)
### Range
10-800
### Type
Floating Point
### Description
Maximum angle from moving forwards and backwards at which it is safe to land. If greater than [MaxPitch (10 = 1 deg)](#MaxPitch-10--1-deg), all angles are safe.

## Slide (10 = 1 deg)
### Range
10-800
### Type
Floating Point
### Description
Maximum angle from sliding left and right at which it is safe to land. If greater than [MaxSlide (10 = 1 deg)](MaxSlide-10--1-deg), all angles are safe.

## Speed
### Range
0-200
### Type
Floating Point
### Description
Maximum horizontal speed at which it is safe to land. This includes forward, backwards, sliding left and sliding right speeds. Does not include downward vertical speed.

## Y Speed
### Range
0-200
### Type
Floating Point
### Description
Maximum downward vertical speed at which it is safe to land. Does not include any horizontal speeds.

## Max Descent Rate
### Range
0-40
### Type
Floating Point
### Description
Affects the speed at which the helicopter loses altitude while holding the decrease altitude key. Default affected keys are W and Number Pad -.

# Helicopter Ropestuff
## Bucket Fill Rate
### Range
0-2000
### Type
Integer
### Description
Affects the rate at which the Bambi bucket fills with water. A value of 0 will prevent the ability to collect water.

## Bucket Dump Rate
### Range
0-2000
### Type
Integer
### Description
Affects the rate at which the Bambi bucket empties of water. This includes both dumping directly from the bucket with B and shooting the water from the water cannon with Space, as well as spilling water by tipping the bucket. A value of 0 will prevent any water from leaving the bucket, allowing for infinite water dumping, but the inability to empty the bucket.

## Rope Load Factor
### Range
8-1000
### Type
Integer
### Description
Effect is currently unknown.

## Rope Tension
### Range
0-1
### Type
Floating Point.
### Description
Affects the smoothness of motion of the rope when the Bambi bucket or rescue harness are colliding with solid objects.

## Water Throw
### Range
0-64
### Type
Integer
### Description
Effect is currently unknown.

## Cannon Force
### Range
10-500
### Type
Floating Point
### Description
Affects the distance which water travels when shot with the water cannon. Default key affected is Space.

# Helicopter Damage Labels
## Min Fire Alt
### Range
-100-100
### Type
Floating Point
### Description
Minimum altitude at which fire will do damage to a helicopter.

## Max Fire Alt
### Range
0-200
### Type
Floating Point
### Description
Maximum altitude at which fire will do damage to a helicopter.

## Depreciate ($/sec)
### Range
0-5
### Type
Floating Point
### Description
Affects the amount of money removed from a helicopter's [New Price ($)](#New-Price-$) per second to determine sale price. Depreciation only occurs while the engine is running.

## Collision Subtract Val
### Range
0-500
### Type
Integer
### Description
How much damage is applied to a helicopter in a single collision. Divide [Max Damage](#Max-Damage) by this to know how many collisions a helicopter can take before being destroyed.

## Repair Dist. Val
### Range
0-100
### Type
Floating Point
### Description
Multiplies [Repair Rate ($/damage)](#Repair-Rate-$damage) per distance to determine repair per damage unit costs when repairing away from the hangar with Control+C.

## Fuel Dist. Val
### Range
0-100
### Type
Floating Point
### Description
Multiplies [Fuel Cost ($/gal)](#Fuel-Cost-$gal) per distance to determine refueling per gallon costs when refueling away from the hangar with Control+C.