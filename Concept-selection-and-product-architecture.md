
## Weights assigned to the prioritized objectives:

|sl no|Objectives|Weightage|
|-----|----------|---------|
|1|Accuracy|9|
|2|Sensitive to obstacles|7|
|3|User friendly|6|
|4|Portable|5|
|5|Rugged|4|

## PUGH chart:

|objectives|weightages|Design idea  1|Design idea 2|Design idea 3|Design idea 4|
|----------|----------|--------|--------|--------|--------|
|Accuracy|9|Datum|0|-|0 |
|Sensitive to obstacles|7|Datum|-|+| 0|
|User friendly|6|Datum|+|++|+|
|Portable|5|Datum|-|0|0|
|Rugged|4|Datum|0|+|+ |
|+ score|***|0|4|22| 10|
|- score|***|0|-13|-7|0 |
|Total|***|0|-9|15|10 |

## The selected design is **Design idea 3**

## Justification:

|Design idea No|objective|Score given|Justification|
|--------------|---------|-----------|-------------|
|1|Accuracy|0|Design idea No 1 is selected as datum|
| |Sensitive to obstacles|0|Design idea No 1 is selected as datum|
||User friendly|0|Design idea No 1 is selected as datum|
||Portable|0|Design idea No 1 is selected as datum|
||Rugged|0|Design idea No 1 is selected as datum|
||
|2|Accuracy|0|Almost same level of accuracy|
| |Sensitive to obstacles|-|low level of sensing ability|
||User friendly|+|better and easy to use|
||Portable|-|slightly heavier |
||Rugged|0|same level of rugged|
||
|3|Accuracy|-|low level of accuracy|
| |Sensitive to obstacles|+|more sensitive to obstacles|
||User friendly|++|easy to understand the mechanism and to use|
||Portable|0|almost same weight |
||Rugged|+|more rugged|
||
|4|Accuracy|0|same level of accuracy|
| |Sensitive to obstacles|0|same level of sensing ability |
||User friendly|+| simple design and easy to use|
||Portable|0|almost same weight |
||Rugged|+| almost same|

## Selected Design:

![whatsapp image 2019-02-17 at 09 24 51 1](https://user-images.githubusercontent.com/47279973/52918156-153d0e80-331a-11e9-8be6-1d61417482d4.jpeg)


## Clustering of functions and sub-functions into subsystems in glass-box:

![capture](https://user-images.githubusercontent.com/47279973/52918281-35b99880-331b-11e9-84fd-88e4197a6fef.PNG)

![capture1](https://user-images.githubusercontent.com/47279973/52918289-45d17800-331b-11e9-9763-becc1b6c3595.PNG)

![capture2](https://user-images.githubusercontent.com/47279973/52918296-5a157500-331b-11e9-9293-c69083dff050.PNG)

![capture3](https://user-images.githubusercontent.com/47279973/52918302-6994be00-331b-11e9-8461-32d66e12bcfb.PNG)

## Sub-system Interaction:

### Sub System 1: User interface

|-|Movement|Obstacle detection|Soil Management|Seed sowing|Water and fertiliser sprinkling|
|-|--------|------------------|---------------|-----------|-------------------------------|
|Energy Interaction|0|0|0|0|0|
|Data Interaction|1|1|0|1|1|
|Material Interaction|0|0|0|0|0|
|Spatial Interaction|0|0|0|0|0|

The user user interface has to transmit data to and from the movement subsystem in order to start or stop the bot and get notified about the completion of task. It has to transmit data to and from the obstacle detection subsystem n order to notify the user when an obstacle is blocking the path of the bot. It has to perform data interaction with seed, water and fertiliser dispensing subsystems in order to make sure that the materials required to get the bot to work are in place.

### Sub System 2: Movement

|-|User Interface|Obstacle detection|Soil Management|Seed sowing|Water and fertiliser sprinkling|
|-|--------------|------------------|---------------|-----------|-------------------------------|
|Energy Interaction|0|0|1|0|1|
|Data Interaction|1|1|0|1|1|
|Material Interaction|0|0|0|0|0|
|Spatial Interaction|0|1|0|0|1|

The movement subsystem has to interact with the movement subsystem by supplying energy required to dig and cover the soil. It has to interact with the obstacle detection subsystem in order to sense presence of obstacles in its proximity. It has to interact with the seed sowing subsystem to drop seeds at fixed intervals, with water and fertiliser sprinkling subsystem for the same purpose. It further has to interact with the fertiliser dispensing subsystem in order to provide power to the  spinning helical shaft.

### Sub System 3: Obstacle Detection

|-|Movement|User Interface|Soil Management|Seed sowing|Water and fertiliser sprinkling|
|-|--------|--------------|---------------|-----------|-------------------------------|
|Energy Interaction|1|0|0|0|1|
|Data Interaction|1|1|0|1|1|
|Material Interaction|0|0|0|0|0|
|Spatial Interaction|1|0|0|0|1|

### Sub System 4: Soil Management

|-|Movement|Obstacle detection|User Interface|Seed sowing|Water and fertiliser sprinkling|
|-|--------|------------------|--------------|-----------|-------------------------------|
|Energy Interaction|1|1|0|0|0|
|Data Interaction|1|1|0|1|1|
|Material Interaction|1|0|0|1|1|
|Spatial Interaction|1|0|0|0|0|

### Sub System 5: Seed Sowing

|-|Movement|Obstacle detection|Soil Management|User Interface|Water and fertiliser sprinkling|
|-|--------|------------------|---------------|--------------|-------------------------------|
|Energy Interaction|0|0|0|0|0|
|Data Interaction|1|1|0|1|1|
|Material Interaction|1|0|1|0|1|
|Spatial Interaction|0|0|0|0|0|

### Sub System 6: Water and fertiliser sprinkling

|-|Movement|Obstacle detection|Soil Management|Seed sowing|User Interface|
|-|--------|------------------|---------------|-----------|--------------|
|Energy Interaction|1|0|0|0|0|
|Data Interaction|1|1|0|1|1|
|Material Interaction|0|0|1|0|0|
|Spatial Interaction|1|0|0|0|0|

## Major subsystem divisions to be worked on by divided up teams
### Movement and Fertiliser dispensing subsystem
#### Team members:
1. 
2.
#### Description:
This subsystem consists of two major parts, the movement mechanism which is run by  a DC motor
and a fertiliser dispensing mechanism which shares the torque produced by the DC motor used for 
movement of the bot.
#### Major components required:
1. Wheels are used for movement
2. DC motor is required to dun the bot and the fertiliser dispensing system
3. A flat belt drive is used for transmission of power from the movement subsystem to the fertiliser dispensing subsystem
4. A container made of acrylic sheets for storage of fertiliser
5. A helical rotating shaft that dispenses the fertiliser
### Seed and water dispensing subsystem
#### Team members:
1.
2.
#### Description
This subsystem consists of two major parts, the seed dispensing subsystem in which a rotor provided with cups is used to dispense the seeds and a water spraying subsystem in which a tap mechanism will be used to spray water at marked intervals.
#### Major components required:
1. Seed container made of acrylic sheets
2. Seed dispensing wheel fitted with cups to dispense the seeds
3. Stepper motor used for rotating the seed dispensing wheel
4. Water tank
5. 