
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

### Sub System 2: Movement

|-|User Interface|Obstacle detection|Soil Management|Seed sowing|Water and fertiliser sprinkling|
|-|--------------|------------------|---------------|-----------|-------------------------------|
|Energy Interaction|0|0|1|0|1|
|Data Interaction|1|1|0|1|1|
|Material Interaction|0|0|0|0|0|
|Spatial Interaction|0|1|0|0|1|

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
