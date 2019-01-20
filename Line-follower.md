This is a classic case for a robot. Using the color sensor on a map with a thick red line it should not be too hard to create a routine to follow the colored line. The logic is not complex. As long as the measured light matches the color to follow, move forward. When it doesn't match, look left and right searching for a match. Once found, proceed moving forward.

`do {`

  `  while (colour == follow) {`

  `  move forward`

  `  }`

  `  while (color != follow) {`

  `  look left and right`

  `  }`

`}`

It took me a while to figure out how to measure the color. In stead of just reading a value from the sensor, we need to create a sampleProvider that can fetch a sample from any of the sensors. Once a sample is taken, it can be read or used to make decisions. The code can be as simple as this:

  `SampleProvider light = lightsensor.getColorIDMode();`

  `float[] sample = new float[light.sampleSize()];`

  `light.fetchSample(sample, 0);`

  `follow = sample[0];`
