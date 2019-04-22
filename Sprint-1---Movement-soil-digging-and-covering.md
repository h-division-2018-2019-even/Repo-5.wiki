# Movement - soil digging and  covering :
## Fabrication plan :
This sub-system will consist of the 4 wheels connected to the base, two of which will be clamped, with to 60-rpm dc motors, to the rear of the base to allow for movement. The other two will be connected to pseudo shafts clamped to the front of the base.
The motors will be connected to dual channel relays connected to the arduino and powered by battery. The arduino code will allow the bot to:

1. Move forward                                                                                                                                                      

2. Turn left/right while moving forward

3. Move backward

4. Turn left/right while moving backward

An ultrasonic sensor in the front of the bot will look out for obstacles(@10cm). The bot will stop when faced by an obstacle.

Apart from  this the bot will have a digger at the front end to dig the soil for sowing seeds. A soil coverer will be placed at the rear end of the bot to cover the soil after seeds have been sown.

## Integration aspect details :
There will be two holes drilled in the base of the bot which will serve the following purpose :

1. To let the seeds, which are dropped by the seed sowing sub-system, through to the hole dug by the  digger.

2. To let the  water pipe through

