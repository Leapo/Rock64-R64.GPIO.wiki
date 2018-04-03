### Implemented
Currently implemented functions:<br>
* Basic GPIO:
  * `GPIO.setmode()`
  * `GPIO.getmode()`
  * `GPIO.setwarnings()`
  * `GPIO.setup()`
  * `GPIO.output()`
  * `GPIO.input()`
  * `GPIO.cleanup()`
* PWM Output:
  * `GPIO.PWM()`
    * `start()`
    * `stop()`
    * `ChangeFrequency()`
    * `ChangeDutyCycle()`
* Interrupts:
  * Not yet implemented

### Planned
Functions still in development:<br>
* `GPIO.wait_for_edge()`
* `GPIO.event_detected()`
* `GPIO.add_event_detect()`
* `GPIO.add_event_callback()`
* `GPIO.remove_event_detect()`