##  Client: 
Mrs.Neha

## Ensemble:
Abhishek saurabh(812), Aditi Hegde(815), Anjali(838), Amar.G.M(859).


   ## Table.1: Questions which helps to design our model

|sl.no|Questions such as|Answers such as|This question helps the designer to|
|-----|-----------------|---------------|-----------------------------------|
|1|Should the bot needs to store the seeds?|Yes,it should|establish objectives|
|2|Should the bot be sensitive to the obstacles?|Yes,it should|establish objectives|
|3|What level of accessibility is desired?|Should be easily accessible by the farmer |establish objectives|
|4|Should the bot carried anywhere easily?|Yes,it should |establish objectives|
|5|Should the bot be rugged in nature?|Yes,it should|establish objectives|
|6|How much area should it cover in a run?|It should run for 100 m^2|establish constraints|
|7|For how many hours it should run?|It should run for 3hours|establish constraints|
|8|What should be the maximum cost the bot?|Rs.4000/-|establish constraints|
|9|What should be the weight of the bot?|Not more then 3kg|establish constraints|
|10|What should be the dimensions of the bot?|Maximum dimenions should be (45X30X25)cm |establish constraints|
|11|How many types of seeds the bot should store?|one type|establish constraints|
|12|How many seeds should the bot store?|500 seeds|establish constraints|
|13|What it must do when it encounters the obstacles?|It should give signal|establish functions|
|14|What it must do after the completion of the task?|Give the signal that the task is over|establish functions|
|15|Should the bot able to cover the seeds with soil after sowing them?|Yes,it should|establish functions|
|16|Should the bot able to water the seeds?|Yes,it should|establish functions|
|17|Should the bot able to dig the soil?|Yes,it should|establish functions|
|18|Do you want the bot to spray fertilizers as well?|Yes,it should |establish functions|
## Table 2.:Survey and Requirements

|From survey|Requriments|
|-----------|-----------|
|Source of power|Usage of ac adapter|
|use of microcontroller|Arduino mega 2560|
|Digging the soil|Use of dc motor|
|Watering the seeds|Water storage tank|
|Sowing the one seed at once|Use of stepper motor| 

### OBJECTIVES:

1.Accuracy

2.Sensitive to obstacles

3.User friendly

4.Portable

5.Rugged.

### Table.3 Pair-wise chart 

|Objectives|Rugged|Sensitive to obstacles|User-friendly|Portable|Accuracy|
|----------|-----|-----------------|-------------|-------------------|----------------------|
|Rugged|***|0|0|0|0|
|Sensitive to obstacles|1|***|1|1|0|
|User-friendly|1|0|***|0|0|
|Portable|1|0|0|***|0|
|Accuracy|1|1|1|1|***|

## Objectives in descending order:

1.Accuracy

2.Sensitive to obstacles

3.User friendly

4.Portable

5.Rugged .


## PROBLEM DEFINITION VERSION 1.1:

Design a seed sowing bot which sows seeds with accuracy,should be sensitive to the obstacles.It must be user-friendly, portable and rugged in nature.

## Constraints:

1.It must run for atleast 3 hours.

2.It must not cost more the Rs.4000/-

3.The weight of the bot should not exceed 3Kg 

4.Maximum Dimensions of the bot 

  length: 45 cm
           
  width : 30 cm
      
  height: 25 cm
5.Storage of seeds(quantity):500

6.Types of seeds to be stored: 1 type

## PROBLEM DEFINITION VERSION 1.2:

Design a seed sowing bot which sows seeds with accuracy,should be sensitive to the obstacles.It must be user-friendly, portable and rugged in nature.It must sow the seeds at a specific distance between them.It must run for at least 3 hours and should not cost more then Rs.4000/-.It should not weight more than 3kgs and the maximum dimensions of the bot must be of length-45cm, width-30cm, height-25cm and it should store 1 type of seed and number of seeds to be store is 500.

## FUNCTIONS :

 1.It should check for the presence of seeds, water and fertilizer.

 2.It should signal if any of the containers containing seeds, water and fertilizer is empty.

 3.It should store seeds, water and fertilizers.

 4.It should signal the user for instructions regarding distance between each seed sowing and dimensions of sowing area.

 5.It should dig the soil.

 6.It should sow the seeds.

 7.It should water the soil.

 8.It should sprinkle fertilizer after watering the soil.

 9.It should cover the seeds with soil.

 10.It should detect of the obstacle.

 11.It should signal after the completion of the process.



## PROBLEM DEFINITION VERSION 1.3:

Design a seed sowing bot which sows seeds with accuracy,should be sensitive to the obstacles.It must be user-friendly, portable and rugged in nature.It must run for at least 3 hours and should not cost more then Rs.4000/-.It should not weight more then 3kgs and the maximum dimensions of the bot must be of length-45cm, width-30cm, height-25cm and it should store 1 type of seed and number of seeds to be store is 500.It should check for the presence of seeds, water and fertilizer.It should signal if any of the containers containing seeds, water and fertilizer is empty.It should store seeds, water and fertilizers.It should signal the user for instructions regarding distance between each seed sowing and dimensions of sowing area.It should dig the soil,sow,cover the seeds with soil and water them.It should detect the obstacles and signal and even signal after the completion of the process.It should spray fertilizer after sowing the seed.
