
![image](https://github.com/user-attachments/assets/88f5c87d-0661-409f-a100-c20d56716b9c)


# Idea 1
I would like to show time as a function of what I'm doing in the day. Right now, these categories of doing are shown in the sketch below. The clock will not be 24 hours, but will instead cycle when I brush my teeth in the morning, one of the few things I reliably do at a specific time of day. 

### Pseudocode:
Input activity into clock:
Create button with dropdown menu
IF mouse is hovering over button display dropdown
Select from dropdown, and type in start and end time
Store start data in an arraylist of all start times
Store end data in an arraylist of all end times
Store activity type in an arraylist of all activities, in order
Ensure that position [i] in each array is always aligned to the same activity

Display activity on clock:
Draw a circle as the background
IF activity is brushing teeth, draw a new background to erase the previous day
Use a for loop to display the day's activities 
Calculate the total time of each activity[i] with end[i]-start[i]
Display each activity with a semicircle STROKE with MAP the angle of startTime to EndTime against 360 deg circle


# Idea 2 - decided as final idea

The beings clock. Based on the time of year and your location (in this case, Fall and NYC), I will create a clock showing the cycles of the living world around us and when they wake up and go to sleep, and when is their time of peak activity. This will be based on data gathered from research, rather than real-time calls to APIs. The time signifying "now" will always be at the 12 o'clock position.



### Pseudocode:
Research and input data about animal sleeping states directly into constant variables
Create an array of all WAKINGTIMES for animal 1 - animal X
Create an array of all SLEEPINGTIMES for animal 1 - animal X
Create an array of the NAMES for animal 1 - animal X

Use MINUTE() and HOUR() to find the CURRTIME
IF CURRTIME is between any given animals' WAKINGTIME and SLEEPTIME, display that animal's specified color or symbol at the 12 noon position on the clock
At the next CURRTIME, shift everything drawn at the previous CURRTIME 1 degree clockwise on the circle
repeat this until all data points are shifted 1 degree clockwise on the clock.


# Idea 3

Using data from: https://a816-dohbesp.nyc.gov/IndicatorPublic/data-features/realtime-air-quality/#:~:text=But%20hour%20to%20hour%2C%20there,people%20sensitive%20to%20air%20pollution. one can see that the AQI shifts drastically throughout the day. 
![image](https://github.com/user-attachments/assets/61e1c237-79f7-4999-8d5c-7e7ebf95da2b)
I would like to create a clock based on this constant change. And to drive home the point that this is dangerous, I would like to display the clock data as a function of how old you would live to if all you ever breathed was air with the current AQI.

### Pseudocode:
DEFINE 2 arrays linking specific AQI thresholds to specific years off life

Use MINUTE() and HOUR() to find the CURRTIME
Use API KEY to read data to the CURRAQI for the CURRTIME
WHILE CURRAQI < AQITHRESHOLD[i]
i++;
CURRAQITHRESHOLD= AQITHRESHOLD[i]
map the CURRAQITHRESHOLD to YEARSOFFLIFE[i];
display the graphic for YEARSOFFLIFE[i];
COUNT++;

REPEAT, shifting the previous graphic rightward 1 slot until COUNT=24, at which point start letting the previous day's data go. 


