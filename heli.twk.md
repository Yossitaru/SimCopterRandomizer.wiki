# Contents
This file contains the individual settings for each of the nine helicopters and the three shared sets of settings for landing, bambi bucket/rescue harness/water cannon, and damage related settings.

# Helicopter Labels
## MaxBank (10 = 1 deg)
### Range
10-800
### Type
Floating Point
### Description
Affects the degree at which the helicopter tilts when turning left and right. Has no effect on turning speed. Default affected keys are Left Arrow and Right Arrow.

## MaxSlide (10 = 1 deg)
### Range
10-800
### Type
Floating Point
### Description
Affects the degree at which the helicopter tilts when sliding left and right. Also affects speed when using these maneuvers. Default affected keys are S and A.

## MaxPitch (10 = 1 deg)
### Range
10-800
### Type
Floating Point
### Description
Affects the degree at which the helicopter tilts when moving forwards and backwards. Also affects speed when using these maneuvers. Default affected keys are Up Arrow, X, Down Arrow and Z.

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
Affects the speed at which the helicopter reaches the [Max YawRate](#Max-YawRate)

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
Affects the rate at which the helicopter reaches the MaxSlide value while holding the slide left and slide right keys. Rate at which the helicopter returns to zero slide and and speed when not holding the slide left or slide right keys is unaffected.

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
Affects the amount of water that can be carried by the bambi bucket.

## Max YawRate
### Range
10-900
### Type
Floating Point
### Description
