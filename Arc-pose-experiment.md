## Arcs
When getting to know the chassis class, I already felt that the `arc` method was not really performing well. That calls for some further experimenting. With a few basic figures using arcs it should be possible to get a better idea of what the possibilities and limits of the arc method are.

### The Figure
The idea of the figure is to start by rotating the robot 90 degrees counterclockwise. Then it will follow an arc with a radius of 25 cm and an angle of 180 (that is clockwise). Taking it 50 cm in front of its starting position. The next arc is one with the same radius, but with a -180 angle, taking the robot 100 cm in front of its starting position. To end the sequence, the robot will follow an arc with a radius of 50 cm and an angle of -180, taking it back to the starting point. It's always a good idea to have it return to base, because that makes it easier to see how accurately it moves.

### The Result
Using Track3rbot with default speeds completely messed up the figure. For the small arcs the robot moved forward for about 50 cm turning very gently to the correct side, and at the end it turned rather sharply to assume close to the correct heading (but completely off its intended position). For the larger arc the robot did pretty well. It turned out that about a 45 cm was the minimum radius for an arc.

### Speed and acceleration
Investigating this problem a bit further, I discovered that adjusting the angle speed and acceleration was the key to get the robot to better follow the arcs, even the smaller arcs. But still the result was not quite good. The arc the robot described had a bigger radius and a smaller angle. I could get around this by multiplying the radius and angle by a certain value (0.92 and 1.1) that worked pretty well for different angles and radiuses. So at least I could get the robot to move the way I wanted.

### In comes the pose
The next step in my investigation of the chassis and its possibilities was to see how the `PoseProvider` works. The function of this method is to use the moves of the chassis to calculate its position and heading. So after every move the pose holds the location (x and y) and heading of the robot, according to its moves. Using the pose in one of my first use cases with straight moves and rotations, the values were nearly perfect. After several moves, the values were less than 0.05 off. But using this with my arcs case, the pose was completely of, because of the tweak I implemented to get the robot to move correctly.

### Conclusion
It is not clear why the arcs are not correct. My best guess is that the fact that the wheels are positioned at opposite corners and one of them is in reverse mode, messes up the arc moves. So the next step will be to build  another robot and repeat these experiments. Let's hope that the new TriBot will yield better results.