Using the wheel, chassis and pilot classes from leJOS I started experimenting. I created some classes to see how the pilot class behaves. The classes make the robot move in a triangle, a square, a hexagon and an octagon. That makes it easier to see how precise its movements are. After a full figure, the robot should be back in its original position.

### Ev3rStorm

At first I used the _Ev3rStorm_ robot and the results were promising. Although it didn't quite turn the right angles. I presumed it was due to the fact that it has legs that move separately, so when it turns on its axis, the wheels don't stick to the correct position relative to the robot. So every turn of the Ev3rStorm would be slightly off.

I decided to build another very simple robot, with a third support wheel. I tried the same classes to check out its movements. I adjusted the wheel diameter and axis width settings of course. But I discovered that the turns were worse than with the Ev3rStorm. I tried adjusting the wheel and axis values, hoping I could get it working correctly. But I soon realized that the support wheel at the back interfered with the rotations. So it was impossible to get the values right.

### Track3rBot

So I thought I'd better build a robot with tracks. Since they really are the only wheels touching the ground and they are symmetrical, that should do fine. But again the rotations of this _Track3rBot_ were not correct. Taking a good look at the movements the robot made, I saw that the force on the front wheels (those connected to the motor) was pulling the robot to that side. Which means that the center of the robot is not where one would think it is. With the center being off, it becomes hard (or impossible?) to make it turn correctly.

### Trac3rbot

So I decided to build a robot with tracks with the motors at _opposite_ sides: the right motor at the front, the left motor at the back . That way I can eliminate the pull of the wheels to one side, as the center of the robot is now also the center of the powered wheels. When I tried this one however, it didn't work as the wheels were moving in _opposite_ directions. So instead of going ahead, it started spinning on the spot and vice versa. So back to building another robot with opposite motors, but this time oriented correctly. It makes for an ugly robot, I have to admit. But the result was somewhat better.

But not quite there yet. The robot was moving _too fast_ which resulted in shaky turns. I first tried setting a different speed to the motors, but that didn't help a lot. After looking a bit further I figured out that the MovePilot class has methods to set the speed of travel and rotation. It even allows to set up an acceleration as well. Doing that resulted in smooth moves of this robot.

### Inverted motors

Looking further into the methods I even discovered that it is possible to invert the direction of the motors! So it should be possible to work with the original opposite-wheels robot, which looked nice and simple. I will try that and use it to create a simple piloting [project](Chassis-experiment).