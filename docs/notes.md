11/11/26 11:30am
Confirmed FPU enabled via scb->cpacr bits 20-21 for cp10 and 22-23 for cp11 ("SCB->CPACR |= ((3UL << (10*2))|(3UL << (11*2)));  /* set CP10 and CP11 Full Access */" in system_stm32g4xx.c)

11/10/26 7:54pm
Set up project, headers, toolchain. Builds. Uploaded to github.

11/09/26 10:00pm
went to the wireless lab and soldered to multiplexers cuz i felt like it

11/08/26 7:57pm
I tried the smaller of the 2 larger magnets, and it saturates until around 5mm. More importantly, I definitely can't put two of them close enough to each other that they won't bind.
Looking at a1 for 1/10th vs 1/16th thickness, imma go with 1/10th. More counts per mm.

11/08/26 2:41pm
![alt text](assets/3.15mm-distance-vs-adc-value.png)
A1 has much better average sensitivity with 3.15mm disk magnet. 13.3 std dev for a1, 4.7 for a2, and the noise-equivalent position error works out in favor of a1.

11/08/26 1:30pm
I'm making the magnet holder press fit tighter, and then I'm gonna try the new characterization jig and see if it gives me more reliable readings.

11/07/26 11:30pm
changed characterization jig setup a good bit.

11/06/26 11:50pm
making a set of shims instead of just trusting the screw

11/06/26 7:30pm
Sensor	Mean (counts)	Variance	σ (counts)
A1	    ~2200	        24.6-27.2	~5.1
A2	    ~2123	        21.0-21.8	~4.6
A3	    ~2070	        18.8-19.7	~4.4

Taking resolution (very very rough) as std dev/slope per sample,
A1: ~5.1 / ~100 counts/mm ≈ 0.05 mm
A2: ~4.6 / ~34 counts/mm ≈ 0.14 mm
A3: ~4.4 / ~16 counts/mm ≈ 0.27 mm

A1 is a clear winner as of right now. I need to decide whether to do a1 a2 with the other three magnets with the same setup, what values i need, etc.

11/06/26 6:36 PM
Sensor	Offset (counts)	Swing at 3 mm, N / S	Swing at 9 mm, N / S	Slope at 6-9 mm (counts/mm)
a1	    ~1990	-1265 / +1796	                -133 / +175	            87 / 134
a2	    ~2036	-679 / +593	                    -86 / +87	            39 / 36
a3	    ~2030	-534 / +404	                    -60 / +70	            30 / 29

Now I'm measuring variance w/ 500 samples at 8mm (chosen arbitrarily based on my swing values)


11/06/26 5:30 PM
Starting with 3mm separation on first 3.15mm disk magnet with A1, south facing sensor, time to sweep.

11/06/26 4:52 PM
Last night I began characterizing. I had to redo the jig because my screw only has 5mm of travel, and while moving the sensor and jig 5mm apart to measure 5-10mm of separation, I got a seam that doesn't line up.
Now, I've made two magnet holders of two different lengths. I'm resetting the screw the holder is mounteed on as far back as it goes for each test. I'm using the ADC to determine polarity and measuring with both polarities as well.
I'm also now averaging 100 samples (we'll see if I need more).
