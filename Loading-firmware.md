1. Download iboot_pc to your PC
2. Compile iboot_pc and add to PATH
3. set up permissions for iboot pc through:
* connect the device that will be flashed with software
* in console execute
`$ ls /dev`
* locate the port your device is connected to (eg. ttyACM0)
* execute the following command in console, to find which group the port belongs to
`stat /dev/ttyACM0`
* add your user to the permission group (this step will cary depending on your system, for example on archlinux you would need to execute the following command in the console 'sudo gpasswd -a YOURUSER uucp'


3. compile iboot for the specified drone configuration 
4. load iboot through stm32cubeprogrammer
5. compile firmware with correct config
6. launch iboot pc with the firmware through cargo objcopy
7. connect drone to pc