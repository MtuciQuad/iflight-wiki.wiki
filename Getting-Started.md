## Contents
1. [Orientation](https://github.com/MtuciQuad/iflight-wiki/wiki/Getting-Started#orientation)
2. [Motor enumeration](https://github.com/MtuciQuad/iflight-wiki/wiki/Getting-Started#motors)
3. [Working frequency](https://github.com/MtuciQuad/iflight-wiki/wiki/Getting-Started#frequency)
4. [Initialisation process](https://github.com/MtuciQuad/iflight-wiki/wiki/Getting-Started#initialisation)

## Orientation
Pitch, Roll and Yaw orientation of axis has been standardised to use the [Aircraft Principal Axis](https://en.wikipedia.org/wiki/Aircraft_principal_axes). Doing so will allow for a more uniform software development, eliminating the confusion of which axis orientation was used where. Regarding the user input, only the knowledge of the orientation of the imu on the flight controller will be required (read more on this in the [IMU](https://github.com/MtuciQuad/iflight-wiki/wiki/IMU) segment).
** picture of orientation **

## Motor enumeration
Motor enumeration is divided into Virtual and Real, where:
* Virtual is what the software uses for clear and streamlined motor mixing
* Real is the motor enumeration on your device as is (more on this in [Configs](ttps://github.com/MtuciQuad/iflight-wiki/wiki/Configs))
<pre>
      virtual:           blitz:
       2cc   1cw         3cc   1cw
        \\   //           \\   //
           o                 o
        //   \\           //   \\
       3cw   4cc         4cw   2cc
</pre>
<br/> ** picture of motor orientation **

## Working frequency

## Initialisation process

## etc...