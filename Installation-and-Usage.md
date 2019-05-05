Explicitly importing R64.GPIO (recommended):
1. Download the entire "R64" folder from the repo.
1. Place the "R64" folder in the same directory as the Python script you're working with.
1. Mark all .py files as executable (chmod +x).
1. Within your script, substitute "`import R64.GPIO as GPIO`" in place of "`import RPi.GPIO as GPIO`".

Spoofing RPi.GPIO:
1. Download the entire "R64" folder from the repo.
1. Rename the "R64" folder to "RPi"
1. Place the "RPi" folder in the same directory as the Python script you're working with.
1. Mark all .py files as executable (chmod +x).
1. Importing via "`import RPi.GPIO as GPIO`" should now work as expected.

Once imported, syntax for implemented functions should be identical to RPi.GPIO.