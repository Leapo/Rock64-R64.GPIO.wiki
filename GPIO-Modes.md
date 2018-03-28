R64.GPIO supports three GPIO modes: ROCK, BOARD, and BCM.

**ROCK** is the default mode, which uses standard Rock64 GPIO numbers.

| GPIO # | Pin # | Pin # | GPIO #
| ------ | ----- | ----- | ------
|        | 1     | 2     |  
| 89     | 3     | 4     |  
| 88     | 5     | 6     |  
|        | 7     | 8     |  64

**BOARD** allows you to use pin numbers when working with GPIOs instead of GPIO numbers.

**BCM** attempts to emulate the layout of the Raspberry Pi's 40-pin header.