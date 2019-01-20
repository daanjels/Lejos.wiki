## Line follower
This is a classic case for a robot. Using the colour sensor on a map with a thick red line it should not be too hard to create a routine to follow the colored line. The logic is not complex. As long as the measured light matches the colour to follow, move forward. When it doesn't match, look left and right searching for a match. Once found, proceed moving forward. In pseudo code:

`do {`

`while (colour == follow) {move forward}`

`while (colour != follow) {look left and right}`

`}`

It took me a while to figure out how to measure the colour. In stead of just reading a value from the sensor, we need to create a sampleProvider that can fetch a sample from any of the sensors. Once a sample is taken, it can be used to make decisions. Example code:

  `SampleProvider light = lightsensor.getColorIDMode();`

  `float[] sample = new float[light.sampleSize()];`

  `light.fetchSample(sample, 0);`

  `follow = sample[0];`

### EV3MEG

So far so good. We'll just have to add some code to create a pilot on top of a wheeled chassis and use that pilot to move forward and look around. Once that is done, we can build a wheeled robot and start testing. One of the 'official' EV3 models that have a colour sensor at the center is the EV3MEG. It looks nice and sturdy, so let's build that one.

It does look nice, but its wheel base is quite wide. And that generates problems when rotating to look left and right. For one thing, the front wheels hardly move when it tries to rotate. With the wide base, the rotation radius is pretty large. So when the robot looks left or right, it does not turn enough to pick Sharpe turns in the line we want to follow.

I'll need to build a robot with a smaller base and preferably with a pivot wheel as well. Making rotations smaller and more accurate. Let's do that and repeat our experiments...