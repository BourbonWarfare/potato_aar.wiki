# Objective
To set out the base data that is to be captured from the server for use by the aar program. 

# Scope
This is from the perspective of the data being collected from the game engine. 

# Summary 
The data captured will be on two different levels. Over all events and specific unit/object data. 

## Packet IDs
* 1 - Debug Message
* 2 - Game Event

## General Unit/Object Events
When sent to the program there would need to be a identifier connected with the given object.
* 1 - Object Created
* 2 - Object Killed
* 3 - Object enters vehicle
* 4 - Object exits vehicle
* 5 - Projectile fired -  definition of projectile needs to be narrowed down
* 6 - Projectile destroyed
* 7 - Marker created
* 8 - Marker removed
* 9 - Marker updated

## Unit/Object Update Data
* 0 - CBA_MissionTime
* 1 - Identifier
* 2 - Position
* 3 - Object Azimuth and Elevation - https://cbateam.github.io/CBA_A3/docs/files/common/fnc_viewDir-sqf.html#CBA_fnc_viewDir

## Projectile Update Data
* 0 - CBA_MissionTime
* 1 - Identifier
* 2 - Position
* 3 - VectorUp and VectorDir Array

## Event Data
* 0 - Event Type
* 1 - CBA_MissionTime
* 2 - Sub-array of relevant data

## Marker Information
* 0 - Marker String ID
* 1 - Alpha
* 2 - Brush
* 3 - Channel
* 4 - Colour
* 5 - Direction
* 6 - Position
* 7 - Shape
* 8 - Size
* 9 - Text
* 10 - Type