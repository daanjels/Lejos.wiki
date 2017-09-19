# Chassis experiment

## Chassis
### WheeledChassis
LeJos provides classes that make it easy to steer a robot with wheels. The _wheeledchassis_ interface provides the basics to do this. One first needs to define a few parameters for the wheeledchassis: the radius of the wheels and the distance of the wheels from the center. Usually the wheels will have the same size and will be equidistant from the center. But they don't have to be. 

### Chassis
Once these parameters are known, the _chassis_ can be used to move your robot.
These are the available moves:
- `travel`: move forward a given distance
- `rotate`: turn on the spot to a given angle
- `arc`: move along an arc with a given radius and angle

There are a number of options as well:
- `setSpeed`: define the speed when traveling (in cm per second)
- `setAccleration`: define the acceleration when traveling (in cm per second per second)
- `setAngularSpeed`: define the speed when rotating
- `setAngularAcceleration`: define the acceleration when rotating

Note: the **arc** move uses both travel and rotation so the lowest speed and acceleration will be used.

## Experiment
### Usecase
A simple set of instructions can show the possibilities of the leJos chassis class and its methods:
1. move forward 50 cm (`travel`)
2. turn right (`rotate`)
3. move forward 50 cm (`travel`)
4. turn right (`rotate`)
5. move along an arc with a radius of 50 cm and an angle of 90 degrees (`arc`)
6. turn right: assume the starting position (`rotate`)

### Speed settings
It is good practice to change the speed and acceleration for the chassis. Using a lower speed will increase the accuracy of your robot. But things could take some time. So having the robot accelerate to the preferred speed, allows for higher speeds. This is certainly the case for traveling. If a robot moves straight ahead over a longer distance high speeds yield accurate results, if an acceleration is used.

**Tip:** you can read the maximum speed from the chassis, so you don't have to guess!

### Acceleration settings
The lower the acceleration, the longer it takes to pick up speed. But lower values tend to be more accurate. Again, this is mostly true for rotations for the robots I have been using.

### Conclusions
Accuracy is quite good. But repeated experiments show that my _Track3rbot_ is not entirely reliable. The tracks provide some friction which makes the moves not as accurate as I would like. A good idea is to repeat this experiment with another robot, using two powered wheels and a support wheel at the back. I've seen that the education set provides a nice turning wheel. The good news is that it is sold separately! So once I get myself one, I will repeat this experiment.

**Recommended values for speed:**
- `travel`: between 10 and 20 (cm/s)
- `rotate`: between 30 and 60 (degrees/s)
- `arc`: between 5 and 10 (degrees/s) -> the greater the radius of the arc, the smaller the speed

**Recommended values for acceleration:**
- `travel`: between 5 and 15
- `rotate`: between 5 and 10
- `arc`: between 2 and 5