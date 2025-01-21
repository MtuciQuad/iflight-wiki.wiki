## Contents
1. [Orientation](https://github.com/MtuciQuad/iflight-wiki/wiki/Getting-Started#orientation)
2. [Motor enumeration](https://github.com/MtuciQuad/iflight-wiki/wiki/Getting-Started#motor-enumeration)
3. [Working frequency](https://github.com/MtuciQuad/iflight-wiki/wiki/Getting-Started#working-frequency)
4. [Initialisation process](https://github.com/MtuciQuad/iflight-wiki/wiki/Getting-Started#initialisation-process)

## Orientation
Pitch, Roll and Yaw orientation of axis has been standardised to use the [Aircraft Principal Axis](https://en.wikipedia.org/wiki/Aircraft_principal_axes). Doing so will allow for a more uniform software development, eliminating the confusion of which axis orientation was used where. Regarding the user input, only the knowledge of the orientation of the imu on the flight controller will be required (read more on this in the [IMU](https://github.com/MtuciQuad/iflight-wiki/wiki/IMU) segment).
<br /> ![Aircraft Principal Axis](https://github.com/MtuciQuad/iflight-wiki/blob/main/aircraft_orientation.jpg)

## Motor enumeration
Motor enumeration is divided into Virtual and Real, where:
* Virtual is what the software uses for clear and streamlined motor mixing
* Real is the motor enumeration on your device as is

<pre>
      virtual:
       2cc   1cw 
        \\   // 
           o   
        //   \\  
       3cw   4cc 
** picture of Virtual motor orientation **
</pre>

<br /> The User will be required to know (or check) the Real enumeration of their motors, and input them into the V2R(Virtual to Real) array in the setup process on any new device (more on this in [Configs](https://github.com/MtuciQuad/iflight-wiki/wiki/Configs)).


## Working frequency
The frequency of the main working loop is fixed at 4000 Hz

## Initialisation process
**Subject to change**
<br /> The device must be set on a solid surface and left undisturbed after connecting the battery, to allow the smooth initialisation of imu and motors, as well as calibration of the gyroscope.
<br /> The sticks on the remote controller must be set to default and the throttle set to 0 before the device can be armed.
