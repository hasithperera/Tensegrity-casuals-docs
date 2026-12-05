---
marp: "true"
paginate: "True"
footer: "**Tensegrity** **Clemson University**  **Casuals**"
theme: neobeam-neonbeam
---
 # Electronics and Program design progress
Team Casuals |  Hasith Perera
<!-- _class: title -->

---
## 10-Nov 

- Populated a single PCB with the Nano and the motor controller
	- Nano starts heating up
	- 3v3: measured at 2.x V
	- Possible faulty board - this needs to be replaced
- Checked PCB for any stray voltages 
- Need to test all the Arduino before soldering
---

## 11-Nov

- Tested the remaining nano 33 IoT boards with USB power, and they both show 3.3v on the output pin and are not heating up (Tested fresh out the box)
- Unit 1:
	- Soldered header pins
	- blink running 
	- 3v3 pin measured: 3.03 V 1629 h
	- Keep it plugged in for 15 mins and monitor temp
---
![bg contain](res/Pasted%20image%2020261112094131.png)

---
![bg contain](res/Pasted%20image%2020261112094225.png)

---
## 13-Nov

| exp_id | kp   | kd   | ki  | Notes                              |     |
| ------ | ---- | ---- | --- | ---------------------------------- | --- |
| 3      | 0.45 | 0.02 | 0   |                                    |     |
| 4      | 0.6  |      |     |                                    |     |
| 5      | 0.8  | 0.02 |     |                                    |     |
| 6      | 0.8  | .1   |     |                                    |     |
| 7      | 1.5  | .1   |     |                                    |     |
| 8      | 1.1  | .1   | .2  |                                    |     |
| 9      | .9   | .02  | 0   |                                    |     |
| 10     | 0.6  | 0.02 |     | repeate exp r>f                    |     |
| 11     |      |      |     | same as 10, no delay               |     |
| 12,13  |      |      |     | same as exp 11; repeatability test |     |
| 14,15  |      |      |     | dropped threshold to 10            |     |
| 16,17  | .8   |      |     |                                    |     |
| 18     |      |      |     | wifi firmware updated              |     |

---
## PID tuning experiments

![bg right contain](res/Pasted%20image%2020261114120815.png)

- PID tuning was done using sent out to UDP
- It was noted that data was intermittent
- WifiNINA firmware was updated to see if this was a stability issue - no change after update
- **Sub 2 second move is the goal**
- <mark> Alternate option is serial/MQTT data transport </mark>

---
## PID serial data

![bg right contain](res/Pasted%20image%2020261114131842.png)

- Data manually saved from the serial monitor
- No time reference; during wired testing, this is fine
- Chose the Green line, this is not the fastest but it has the least error
---

- [x] Motor drive test ✅ 2026-11-11
	- [x] Motor A - Strut 1 ✅ 2026-11-11
- [x] Encorder testing ✅ 2026-11-11
- [x] Wifi ✅ 2026-11-14
	- [x] Basic network ✅ 2026-11-14
	- [x] UDP testing - async responce ✅ 2026-11-14
	- [x] Set up my wifi extender as the network interface ✅ 2026-11-12
---
- [ ] PID controller
	- [x] Tuning and engineering plots to show the tuning ✅ 2026-11-14
	- [x] UDP data send ✅ 2026-11-14
		- This has some stability issues; may be due to its UDP and dropped traffic
	- [x] MQTT test for high-speed data output ✅ 2026-11-20
		- [x] Need to find a way to run an MQTT server on Mac ✅ 2026-11-14
			- Dockers
			- [x] fix firewall issue ✅ 2026-11-20
	- [x] Test both motors ✅ 2026-11-20
	- [x] Implement motor state using global status array ✅ 2026-11-20
---
- [ ] Controller interface
	- [x] Basic length set packet ✅ 2026-11-14
		- `aabbccxxxx` : v1
		- [ ] add more config :v2
			- [x] `aabbccxMO` ✅ 2026-11-21
				- S:specifies  simultaneous mode
				- M: int 8: use binary shift to select motors 
					- M & (1<< strut_id)
					- can get more than one strut to respond
			- [x] `aabbccxMS`: schedule move ✅ 2026-11-21
				- save move config for specific motor 
				- add an mqtt response
			- [x] `xxxxxxML`: load and execute last scheduled move to the selected struts by the load cmd ✅ 2026-11-21
				
	- [x] Test mode packet ✅ 2026-11-16
		- Need to implement this to only test one motor at a time when both motors are installed
		- Packet spec: `aabbccxSMT`
			- T: test mode
			- M: 0/1 specify which motor to activate
			- S: strut ID
		- [x] Check for a possible bug in this code, memory over write #Hasith #bug ✅ 2026-11-16
	- [x] Data request packets ✅ 2026-11-19
		-  `xxxxxxMSR`: Packet spec
			- S: strut id , if S='A' every strut responds
			- A: acceleration data
			- M: specified mode
				- `V`: vibe test mode
					- 30 s High speed data dump
				- P : PID mode
	- [ ] Drop mode
		- `xxxxxxxxxD`: packet spec
			- D: Drop mode
		- Drop loop
			- Detect acceleration vector
				- Export data to MQTT
				- detect drop
			- Increase tension for all motors
				- Use current sensor as feedback to limit power draw
				- Export data to MQTT
	- [x] Init packet `I` - v2 ✅ 2026-11-16
		- `aaaaAsBBmI` 
		- All capital letters are packet separators 
		- **aaaa** : contains a 4-digit count
		- **S**: strut id
		- **M**: motor id
		- Modified packet due to implementation details
	- [x] Halt packet ✅ 2026-11-19
		- ---- ---SMH
		- S: 0/1/2
		- If needed --- to halt individual motor
			- M: 0/1/2
				- 2 is stop all motors in the strut
	- [ ] IP packet
		-  `ccc.dddxxN`
			- N: Network mode
			- ccc.ddd :  is the last part of the IP, assuming a 192.168.ccc.ddd address
			- [ ] if its a `c.dd\0` truncate the string with 
	- [ ] Ack packet -Reply
		- `xxxxAsBBmA`
	- [ ] Robot handshake
		- Send init packet data to all struts 
			- two packets 
			- wait for ack from strut all struts
		- send Network packet
---
# Python controller

- [x] Basics fwd,rev,stop and custom setpoint interface ✅ 2026-11-12
- [ ] Send init packet
- [ ] Drop mode packet
- [ ] Data request packet

---
# IMU basics

- docs[ here](https://docs.arduino.cc/tutorials/nano-33-iot/imu-accelerometer/)
- [x] MQTT data send ✅ 2026-11-16
	- [x] plotting on android ✅ 2026-11-16
	- [ ] save data in python or write a program to out put knobs touching the ground

- This is the orientation ?
	- I think $a_y > M_0$ 
	  
![bg left contain](res/Pasted%20image%2020261114143746.png)

---
## MQTT data rates

- [x] MQTT spy plotting and recieve ✅ 2026-11-14
	- Check the max supported data rate and packet loss compared to UDP
	- 100 data points were sent in `~120 ms`
- [ ] Redo PID experiments with MQTT and compare results

![bg left contain](res/Pasted%20image%2020261114231226.png)

---
# Gyro and Acc - todo

- [x] Basic data read ✅ 2026-11-16
- [ ] Avg and data send 
- [x] Data request packet ✅ 2026-11-30

---
# Current sensor 

- Basics info: https://cdn-learn.adafruit.com/downloads/pdf/adafruit-ina260-current-voltage-power-sensor-breakout.pdf
	- [ ] current readings during drop mode
	- [ ] apply a feedback in the drop mode to reduce speed to maintain a low current
----
# Tangent - Docker install on Mac

- Followed the tutorial [here]( https://docs.docker.com/desktop/setup/install/mac-install/)
- **Docker** is running fine:
	- I can connect to it locally using my Mac
	- but my firewall rules are not allowing in coming connections
		- Talk to IT to add an exception to 1883
- Pending
	- Run it on a Pi or use my linux PC to test it
	- [x] I can run `mosquitto`  on termux on my android ✅ 2026-11-14
		- [x] Need to test data rates ✅ 2026-11-16
		- [ ] test with an increasing counter, simulating the rotating encoder
---
## init cmd - aaaaAsBBmI

- Changed the command syntax to fix memory issues
- Tested the structure via UDP
- Two packets are needed with the v2 syntax to set the init conditions

![](res/Pasted%20image%2020261116221955.png)

---
## MQTT PID experiments

| exp_id | params               |
| ------ | -------------------- |
| 29     | Kp=.8,Ki=0, Kd=.01;  |
| 30     | Kp=.4,Ki=0, Kd=.01;  |
| 34     | Kp=.4,Ki=0, Kd=.2;   |
| 35     | Kp=1.5,Ki=0, Kd=.01; |

---
## We can get high-speed data now !

![center](res/Pasted%20image%2020261117100843.png)
Figure shows encoder A count with different PID tuning coefficients. We selected the $k_p=0.8$ solution as out final setting

---
## Update - Nov 20

 - We worked on trying to design a gait for the robot
- was not completely successful
	- we got it to do one flip but then it laid flat on the tabel
- My python commanding system needed to be improved to be able to do multiple moves at once
	- this is a capability the arduino have by design but I have not implemented a way to to in python
	- [x] Robot state command ✅ 2026-11-21
	- [x] load steps from a external file for full gait and repetability ✅ 2026-11-21

---
## Update- Nov 21

- Replaced the robot strings and reduced the fix string distance at 18-19 cm
- New configuration was much batter than all the previous configurations we have had in the past
- Designed a python program to test gaits `test_move.py` where we can command all 6 motors at the same time
	- gait is saved as text files
	- Calibration has to be done manually still at startup
	-  implement a calib save and load function #Hasith 
		- This is not useful 

---
### Initial Measurement/Calibration Testing

- test the accuracy of motor movement
	- There is some error probably due to internal initial calibration

![bg contain right](res/IMG_0406%201.jpg)

---
![](res/IMG_0407%202.jpg)

---
## Gait file spec

- Comment syntax is `#`
- Valid moves contain 6 comma separated ints.
- each line is evaluated for incoming commands
- Current command
	- `d` - delay (4 s delay needed after moves, to let them complete)
	- `ds` - delay short
	- `h` - halt (stop all motors)
	- `e` - end gait
---
![center](res/Pasted%20image%2020261122014430.png)

Robot standing on its own with the new configuration

----
# Nov - 22

- Made the battery charging system and connector cables needed
- Charge cell at 4.2 V
- [ ] Implement voltage monitoring on the Arduino #Hasith 
- [x] Print new strut for experiments #Justin ✅ 2026-11-23

---
## 23 - Nov

Notes: Base config
```
mqtt:1,2564,3679
mqtt:2,3780,3723
mqtt:0,2088,3499
```

- Verify the calibration
- New  ground state:
```
	mqtt:2,2559,2516
	mqtt:1,2769,3610
	mqtt:0,2333,2799
```

---
## FINAL GAIT

```
# A,B,C,D,E,F,G
200,200,200,200,200,200
delay
# modified 24-Nov better calib
130,100,200,190,180,200 
delay
# flip 1 
250,70,250,180,80,70
delay
# flip ready2
210,200,150,120,110,180
delay
# flip 2
90,70,90,250,230,200
delay
# flip ready 3
200,210,150,180,180,130
# flip 3
200,210,70,80,200,130
delay
200,200,200,200,200,200
delay
h
end
```

---
## Reference Doc from [the Yale paper](https://arxiv.org/pdf/2501.15078)

![bg right contain ](res/Pasted%20image%2020261124153941.png)

```
## Single move
 [[1, 1, 0.1, 1, 1, 0.1], [0, 1, 1, 0, 1, 0.1] 
 
 ## three rotations with mapping
 [[1, 1, 0.1, 1, 1, 0.1], [0, 1, 1, 0, 1, 0.1], 
 [1, 0.1, 1, 1, 0.1, 1], [1, 1, 0, 1, 0.1, 0], 
 [0.1, 1, 1, 0.1, 1, 1], [1, 0, 1, 0.1, 0, 1]]
```

---
- Const string were measured: ref image for more
- M00,M10,21 is on the ground in `g` mode

```
# modified 24-Nov better calib
# v1
# 130,100,160,190,184,200 
# post drop
130,150,160,190,184,200 
delay
r
ds

# flip 1 
250,70,250,180,80,70
# test step 21 > 72
delay
r
ds

# flip ready2
210,200,150,120,110,180
delay
r
ds

# flip 2
90,70,90,250,230,200
delay
r
ds

# flip ready 3
#v1
200,210,150,180,180,130 


# stabalize the move #v2
# 200,150,150,180,180,130 

#v3
# 200,150,150,180,140,130 
delay
r
ds

# flip 3
# v1
200,210,70,80,200,130
delay
# there is a while in 10
h 
r
ds

# 130,80,160,190,180,200 - v1 
130,80,160,190,180,190
delay
r
ds
200,200,200,200,200,200
delay

end

```

---
# Vibration Testing process

- Data file format: `time,millis,x,y,z,topic`
- topic: this is not needed for your work, you can drop that data
- `x,y,z` are acceleration components,
- each experiment have at least one drop and may be more,
- Experiment sequence: set fix height, hold it stable at that hight for ~2 s and then drop it
- file name syntax: `mqtt_log_<exp id>.csv`

---
## Validation id nos

| Experiment ID         | Note                                                   |
| --------------------- | ------------------------------------------------------ |
| 63                    | Testing Strut 0                                        |
| 64                    | TPU Flat Strut - Bad Data                              |
| 66                    | TPU Flat Strut - Random Vibration Testing Verification |
| 67                    | TPU Flat Strut - Bad Data - No readings after 1.4 sec  |
| 68                    | TPU Flat Strut - Waist Height, free fall               |
| 69                    | PLA Cap - Bad data - no constant height                |
| 70, 71 (junk), 75, 82 | Repeat PLA with constant height                        |
| 76, 77                | TPU Cap                                                |
| 78, 79                | Hollowed PLA Cap with TPU Cover                        |
| 80, 81                | Original PLA Cap with TPU Cover                        |
| 82, 83                | Potential PLA experiment (all other struts off)        |

---
## MQTT plotting

- Added MQTT JSON repackaging of data via python to make real time plotting 
- Image shows configuration that needs to be set in order to plot the data

![bg contain right](res/Pasted%20image%2020261203232019.png)