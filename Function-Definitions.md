### Basic GPIO
**GPIO.setmode(mode)**<br>
Sets the desired GPIO mode.

Argument     | Options
:----------: | :---
mode         | ROCK (default), BOARD, BCM

<br>**GPIO.getmode()**<br>
Returns the current GPIO mode in the form of ROCK, BOARD, or BCM

<br>**GPIO.setwarnings(state)**<br>
Sets the desired warning mode.

Argument     | Options
:----------: | :---
state        | True, False

<br>**GPIO.setup(channel, direction, pull_up_down, initial)**<br>
Configures a new GPIO export.

Argument     | Options
:----------: | :---
channel      | ROCk, BOARD, or BCM number.
direction    | GPIO.IN, GPIO.OUT
pull_up_down | GPIO.PUD_DOWN (default), GPIO.PUD_UP
initial      | GPIO.LOW (default), GPIO.HIGH

<br>**GPIO.output(channel, var_state)**<br>
Sets the output state of a GPIO export.

Argument     | Options
:----------: | :---
channel      | ROCk, BOARD, or BCM number.
var_state    | GPIO.LOW, GPIO.HIGH

<br>**GPIO.input(channel)**<br>
Returns the current state of a GPIO export.

Argument     | Options
:----------: | :---
channel      | ROCK, BOARD, or BCM number.

<br>**GPIO.cleanup(channel)**<br>
Cleans up the specified GPIO export. If no channel is specified, cleans up all GPIO exports.

Argument     | Options
:----------: | :---
channel      | ROCK, BOARD, or BCM number.

<br>

### PWM Outputs
**p=GPIO.PWM(channel, frequency)**<br>
Creates a new PWM object "p"

Argument     | Options
:----------: | :---
channel      | ROCK, BOARD, or BCM number.

<br>**p.start(dutycycle, pwm_precision)**<br>
Starts the background process "p", with desired duty cycle and precision

Argument      | Options
:-----------: | :---
dutycycle     | Number between 1 and 100 (%)
pwm_precision | GPIO.HIGH (default), GPIO.LOW

<br>**p.stop()**<br>
Stops the background process "p"

<br>**p.ChangeFrequency(frequency)**<br>
Change the frequency of "p"

Argument      | Options
:-----------: | :---
frequency     | Number (Hz)

<br>**p.ChangeDutyCycle(dutycycle)**<br>
Change the duty cycle of "p"

Argument      | Options
:-----------: | :---
dutycycle     | Number between 1 and 100 (%)

<br>

### Interrupts
Work in progress...
