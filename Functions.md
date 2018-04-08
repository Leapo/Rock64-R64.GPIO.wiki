For detailed information about each function, see the [Function Definitions](https://github.com/Leapo/Rock64-R64.GPIO/wiki/Function-Definitions) page.
* [Basic GPIO](https://github.com/Leapo/Rock64-R64.GPIO/wiki/Function-Definitions#basic-gpio):
  * `GPIO.setmode()`
  * `GPIO.getmode()`
  * `GPIO.gpio_function()`
  * `GPIO.setwarnings()`
  * `GPIO.setup()`
  * `GPIO.output()`
  * `GPIO.input()`
  * `GPIO.cleanup()`
* [PWM Output](https://github.com/Leapo/Rock64-R64.GPIO/wiki/Function-Definitions#pwm-outputs):
  * `GPIO.PWM()`
    * `start()`
    * `stop()`
    * `ChangeFrequency()`
    * `ChangeDutyCycle()`
* [Interrupts](https://github.com/Leapo/Rock64-R64.GPIO/wiki/Function-Definitions#interrupts):
  * `GPIO.wait_for_edge()`
  * `GPIO.event_detected()`
  * `GPIO.add_event_detect()`
  * `GPIO.add_event_callback()`
  * `GPIO.remove_event_detect()`