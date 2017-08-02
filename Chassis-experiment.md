# Chassis experiment

## Chassis
### WheeledChassis
LeJos provides classes that make it easy to steer a robot with wheels. The _wheeledchassis_ interface provides the basics to do this. One first needs to define a few parameters for the wheeledchassis: the radius of the wheels and the distance of the wheels from the center. Usually the wheels will have the same size and will be equidistant from the center. But they don't have to be. 

### Chassis
Once these parameters are known, the _chassis_ can be used to move your robot.
These are the available moves:
- _travel_: move forward a given distance
- _rotate_: turn on the spot to a given angle
- _arc_: move along an arc with a given radius and angle

But there are a number of options as well:
- _setSpeed_: define the speed when traveling (in cm per second)
- _setAccleration_: define the acceleration when traveling (in cm per second per second)
- _setAngularSpeed_: define the speed when rotating
- _setAngularAcceleration_: define the acceleration when rotating

Note: the arc move uses both travel and rotation so the lowest speed and acceleration will be used.

## Experiment
### showcase
A simple set of instructions can showcase the leJos chassis class and its methods:
1. move forward 50 cm (_travel_)
2. turn right (_rotate_)
3. move forward 50 cm (_travel_)
4. turn right (_rotate_)
5. move along an arc with a radius of 50 cm and an angle of 90 degrees (_arc_)
6. turn right: assume the staring position (_rotate_)

### speed settings
