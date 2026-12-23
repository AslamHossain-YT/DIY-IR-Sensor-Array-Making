# How the code works

`Sensor-Analog-Read.ino` is the simplest possible test sketch for an 8-channel TCRT5000 IR sensor array built by hand (see `Steps.pdf` for the build steps): it just reads all 8 sensors directly on 8 analog pins (no multiplexer) and prints their raw values to Serial, so you can confirm each sensor works and note its black/white readings before using it in a line-follower.

## How it works
- `Read_ADC()` calls `analogRead()` on analog pins 7 down to 0, storing each result into `sensorADC[0..7]` (sensor 0 = pin A7, sensor 7 = pin A0).
- `loop()` calls `Read_ADC()` and prints all 8 values, comma-separated, once per pass.

## Using it
1. Wire each of the 8 sensors to one analog pin, A0 through A7.
2. Upload the sketch and open the Serial Monitor (9600 baud).
3. Move the array over your line and background floor while watching the printed numbers — note the high and low value for each sensor; you'll use the midpoint of those as that sensor's threshold when building the full line-following code (see this channel's other line-follower repos for the PID logic that builds on this kind of raw reading).
