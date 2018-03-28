R64.GPIO supports three GPIO modes: ROCK, BOARD, and BCM.

**ROCK** is the default mode, which uses standard Rock64 GPIO numbers.<br>
**BOARD** allows you to use pin numbers when working with GPIOs instead of GPIO numbers.<br>
**BCM** attempts to emulate the layout of the Raspberry Pi's 40-pin header.<br>

Pi-2 Bus

Pin# (BOARD) | GPIO# (ROCK) | GPIO# (BCM)
------------ | ------------ | -----------
3            | 89           |  
5            | 88           |  
8            | 64           |  
10           | 65           |  
12           | 67           |  
15           | 100          |  
16           | 101          |  
18           | 102          |  
19           | 97           |  
21           | 98           |  
22           | 103          |  
23           | 96           |  
24           | 104          |  
26           | 76           |  
27           | 68           |  
28           | 69           |  
32           | 38           |  
33           | 32           |  
35           | 33           |  
36           | 37           |  
37           | 34           |  
38           | 36           |  
40           | 35           | 

Pi P5+ Bus

Pin# | Pin# (BOARD) | GPIO# (ROCK) | GPIO# (BCM)
---- | ------------ | ------------ | -----------
1    | 43           |              | 