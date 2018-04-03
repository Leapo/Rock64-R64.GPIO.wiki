### Basic GPIO
**GPIO.setmode(mode)**<br>
Sets the desired GPIO mode.
* "mode" : ROCK (default), BOARD, BCM


**GPIO.getmode()**<br>
Returns the current GPIO mode.
* Returns: Current GPIO mode in the form of ROCK, BOARD, or BCM


**GPIO.setwarnings(state)**<br>
Sets the desired warning mode.
* "state" : True, False


**GPIO.setup(channel, direction, pull_up_down, initial)**<br>
Configures a new GPIO export.
* "channel" : ROCk, BOARD, or BCM number.
* "direction" : GPIO.IN, GPIO.OUT
* "pull_up_down" : GPIO.PUD_DOWN (default), GPIO.PUD_UP
* "initial" : GPIO.LOW (default), GPIO.HIGH


**GPIO.output(channel, var_state)**<br>
Sets the output state of a GPIO export.
* "channel" : ROCk, BOARD, or BCM number.
* "var_state" : GPIO.LOW, GPIO.HIGH


**GPIO.input(channel)**<br>
Returns the current state of a GPIO export.
* "channel" : ROCk, BOARD, or BCM number.

**GPIO.cleanup(channel)**
Cleans up the specified GPIO export. If no channel is specified, cleans up all GPIO exports.
* "channel" : ROCk, BOARD, or BCM number.

### PWM Outputs
**GPIO.PWM()**<br>
start()<br>
stop()<br>
ChangeFrequency()<br>
ChangeDutyCycle()<br>

### Interrupts
Work in progress...
