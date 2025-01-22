## Contents
1. [Configs, the DOs and DON'Ts](https://github.com/MtuciQuad/iflight-wiki/wiki/Remote-control/_edit#configs-the-dos-and-donts)
2. [Switching On](https://github.com/MtuciQuad/iflight-wiki/wiki/Remote-control/_edit#switching-on)
3. [Binding](https://github.com/MtuciQuad/iflight-wiki/wiki/Remote-control/_edit#binding)
4. [Controls](https://github.com/MtuciQuad/iflight-wiki/wiki/Remote-control/_edit#controls)
5. [Channels bindings](https://github.com/MtuciQuad/iflight-wiki/wiki/Remote-control/_edit#channels-bindings)
6. [Custom Voice & Sounds](https://github.com/MtuciQuad/iflight-wiki/wiki/Remote-control/_edit#custom-voice-&-sounds)


## Configs, the DOs and DON'Ts
Throughout the development cycle, the Radiomaster series controllers are used, thus the config file for the correct settings can be found [HERE](https://github.com/MtuciQuad/iflight-wiki/blob/main/model00.yml).
If you wish to configure the controller yourself, firstly check which radio control protocol your drone is using.
If you are using the **TBS Agent** protocol:
1. Open settings and select TBS Agent
2. From the list select your drone's reciever (eg. XF Nano RX)
3. Select Output Map and set Output 1 to n.i.SBUS

If you are using the **Express LRS** protocol:
1. Open settings and select ExpressLRS
2. Select Other Devices(at the bottom of the list)
3. From the list select your drone's reciever
3. Select Protocol and set it to inverted SBUS


### _**NEVER turn the controller on without connecting the antenna first!**_
_This can lead to permanent remote controller damage!_

## Switching On
Before the controller is switched on, all switches must be set to their default position (UP) and the throttle stick must be set to zero.

## Binding
Binding procedures for [ELRS](https://www.expresslrs.org/quick-start/binding/#traditional-binding) and [TBS Agent](https://www.team-blacksheep.com/media/files/tbs-agentx-manual.pdf?srsltid=AfmBOoom8rcAm1Y3tjg2RO2xfSQnErON8jGMtc6A5yoi82tG9-E948a5)


## Controls
Using the Radiomaster controller as an example, the configuration of important sticks used for the drone control can be seen below:
> * SA - Motor switch, where UP is ON, DOWN is OFF
> * SB - Arm switch, where UP is UNARMED, MID is N/A, DOWN is ARMED
> * SC - Flight mode selector, where UP is ACRO, MID is STAB, DOWN is N/A(for now)
> * SD - Reboot, used for the development process, for easy re-flashing of updated software
> * LEFT STICK horizontal - Yaw control with setpoint at 0
> * LEFT STICK vertical - Throttle control from -100 to 100
> * RIGHT STICK horizontal - Roll control with setpoint at 0
> * RIGHT STICK vertical - Pitch control with setpoint at 0, **_Pitch control is inverted!_**
> * T1-T4 - T4 and T3 are responsible for Left stick offsets, T2 and T1 are responsible for Right stick offsets

![Radiomaster remote controler controls](https://github.com/MtuciQuad/iflight-wiki/blob/main/radiomaster.jpg)

## Channels bindings
This section will only be relevant in the development process as a reference:
> * SA - CH5
> * SB - CH6
> * SC - CH7
> * SD - CH8
> * LEFT STICK horizontal - CH4
> * LEFT STICK vertical - CH3
> * RIGHT STICK horizontal - CH1
> * RIGHT STICK vertical - CH2
> * LEFT BUMPER - CH9
> * RIGHT BUMPER - CH10

## Custom Voice & Sounds
Will add this at a later date. Overall a very easy procedure, just use audacity to select the correct frequency of ??? and use the .wav file format; load only directly to the SD card.