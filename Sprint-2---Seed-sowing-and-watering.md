## Seed sowing and watering :
## Fabrication :
This sub-system is has two major divisions : 

1. Seed Sowing

2. Watering

The seed sowing division has a seed storing box(11x5x6 cm) with a cutout at the front to make way for the seed sowing wheel(4cm radius) which has 4 wedges cutout in it to get the seeds out of the box and drop them through the funnel into the ground. The seed sowing wheel is run by a 30rpm dc motor which is connected through a single channel relay to the arduino and powered by the battery.

The watering division consists of a water tank(10x5x5 cm) with two holes one for the outlet water pipe and the other for water inlet. A 9v submersible water pump is used to pump water to the ground.

## Integration aspect details : 
The funnel of the seed sowing division goes through a hole in the base of the bot.

The water pipe of the watering division goes through a hole in the base as well.

The seed sowing and watering operation stop when the movement sub-system encounters an obstacle.