Explicitly importing R64.GPIO (recommended):
1. Download the entire "R64" folder from the repo.
1. Place the "R64" folder in "/usr/local/lib/python2.7/dist-packages/"
1. Mark all .py files within the "R64" folder, and subfolders, as executable (`chmod +x`).
1. Within your script, substitute "`import R64.GPIO as GPIO`" in place of "`import RPi.GPIO as GPIO`".

Spoofing RPi.GPIO:
1. Symlink the "R64" folder to "RPi" ( `ln -s /usr/local/lib/python2.7/dist-packages/R64 /usr/local/lib/python2.7/dist-packages/RPi` )
1. Importing via "`import RPi.GPIO as GPIO`" should now work as expected.

Once imported, syntax for implemented functions should be identical to RPi.GPIO.