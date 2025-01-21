## Configs, the DOs and DON'Ts
Throughout the development cycle, the Radiomaster series controllers are used, thus the config file for the correct settings can be found [HERE]().
If you wish to configure the controller yourself, ensure:
1. Select tbsagent
2. inside the reciever on the drone (eg xfnano rx) output map, select n i sbus

if express lrs
1. select ^^
2. at the bottom in other devices, selecty the reciever on the drone
3. protocol - select inverted sbus


### _**NEVER turn the controller on without connecting the antenna first!**_
_This can lead to permanent remote controller damage!_

## Switching On
Before the controller is switched on, all switches must be set to their default position (UP) and the throttle stick must be set to zero.

## Binding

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
This section will only be relevant in the dev process as a reference:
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