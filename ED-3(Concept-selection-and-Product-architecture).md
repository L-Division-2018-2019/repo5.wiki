##  Weights assigned to prioritized objectives 

Objectives|Weightage
-|-
Collect waste|9
Remotely used|8
Easy to operate|7
Transportable|6
Water proof|5


## Pugh chart

|Objective|Weightage|Design 1|Design 2|Design 3|Design 4|Design 5|
|---------|---------|--------|--------|--------|--------|--------|
|Collect waste|10|-|+|+|Datum|+
|Remotely used|7|+|+|+|Datum|+
|Easy to operate|8|+|-|+|Datum|0
|Easy to carry|7|0|+|-|Datum|-
|Water proof|6|0|+|+|Datum|-
|Cost|8|-|--|-|Datum|-
|+Score||15|30|31|0|24
|-Score||18|24|15|0|14
|Total||-3|6|16|0|10

## Justification to Pugh chart

Design No|Objectives|Score given|Justification|
-|-|-|-|
1.|Collect waste|-10|Less amount of waste is collected at a time
||Remotely used|7|It can be controlled through remote
||Easy to operate|8|Operation of model involves only controlling the robot directions so it is easy to operate
||Easy to carry|0|As compared to datum there is no difference in objective
||Water proof|0|As compared to datum there is no difference in objective
||Cost|-8|The conveyor belt used is longer in length so it costs more than the datum

Design No|Objectives|Score given|Justification|
-|-|-|-|
2.|Collect waste|10|It can collect any kind of waste
||Remotely used|7|It can be controlled through remote
||Easy to operate|-8|It involves more buttons as a result it is more complicated to operate
||Easy to carry|7|It is compact in size compared to datum
||Water proof|6|It can even work during rainy season
||Cost|-16|Motors used are more, hence it will be expensive

Design No|Objectives|Score given|Justification|
-|-|-|-|
3.|Collect waste|10|It can collect any kind of waste
||Remotely used|7|It can be controlled through remote
||Easy to operate|8|Operation of model involves only controlling the robot directions so it is easy to operate
||Easy to carry|-7|It is not compact in nature
||Water proof|6|It can even work during rainy season
||Cost|-8|Wheels and conveyor belt used are large in size 

Design No|Objectives|Score given|Justification|
-|-|-|-|
5.|Collect waste|10|It can collect any kind of waste
||Remotely used|7|It can be controlled through remote
||Easy to operate|0|As compared to datum there is no either complexity or easiness in robot to operate
||Easy to carry|7|It is not compact in nature
||Water proof|-6|It cannot be used during rainy season
||Cost|-8|The mesh conveyor belt used is long in length so it costs more than datum

## Selected design

![design3](https://user-images.githubusercontent.com/46918260/53137140-9eb54080-35a7-11e9-9c0e-56befae2409d.PNG)


## Identified list of sub systems

Sl.no|Sub system name
-|-
1|Locomotion
2|collect the waste
3|Place the waste on separator 
4|Separate the waste from sand
5|Put the waste in trash pan

## System Interaction details table

Locomotion
-

Interaction|Collect the waste|Place the waste on separator|Separate the waste from the sand|Put the waste in trash pan
-|-|-|-|-
Energy Interaction|1|1|1|1
Data Interaction|1|1|0|1
Material Interaction|1|1|1|1 
Spatial Interaction|1|0|0|0
Explanation: Locomotion interacts through energy with all the subsystem because it will operate only when electrical signals are given. Even it will interact through material point of view(waste) with all the subsystems.

Collect the waste
-

 Interaction|Locomotion|Place the waste on separator|Separate the waste from the sand|Put the waste in trash pan
-|-|-|-|-
Energy Interaction|1|1|0|1
Data Interaction|1|1|0|1
Material Interaction|1|1|1|1
Spatial Interaction|1|1|0|0
Explanation: Collect the waste has energy interaction with all the subsystems except separate the waste from the sand because as it is not necessary to pass the electrical signals. But it will have material interaction with all the subsystems.

Place the waste on separator
-

 Interaction|Locomotion|Collect the waste|Separate the waste from the sand|Put the waste in trash pan
-|-|-|-|-
Energy Interaction|1|1|0|1
Data Interaction|1|1|0|1
Material Interaction|1|1|1|1
Spatial Interaction|0|1|0|1

Explanation: This system interacts with locomotion through Energy,data,material interactions. When the robot is moving, the signals are passed through which it collects the waste i.e material interaction.

Separate the waste from the sand
-

 Interaction|Locomotion|Collect the waste|Place the waste on separator|Put the waste in trash pan
-|-|-|-|-
Energy Interaction|0|0|0|0
Data Interaction|0|0|0|0
Material Interaction|1|1|1|1
Spatial Interaction|0|0|0|0
Explanation: Separate the waste from the sand will not have energy interaction with any subsystem, because electrical signals are not required to separate the waste from the sand. But it will have material interaction with all the subsystem.

Put the waste in trash pan
-

 Interaction|Locomotion|Collect the waste|Place the waste on separator|Separate the waste from the sand
-|-|-|-|-
Energy Interaction|0|0|0|0
Data Interaction|0|0|0|0
Material Interaction|1|1|1|1
Spatial Interaction|0|0|1|0
Explanation: Put the waste in trash pan will not have energy interaction with any subsystem, because electrical signals are not required to separate the waste from the sand. But it will have material interaction with all the subsystem.

