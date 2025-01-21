## Follow these 8 easy steps to flash the bootloader and firmware to the new device

1. Clone the iboot repository and compile for the specified drone configuration by enabling the correct feature in Cargo.toml
2. Generate a binary file with `cargo objcopy --release -- -O binary iboot.bin` 
3. Erase flash memory from the device and load iboot.bin through stm32cubeprogrammer
4. Clone the iboot_pc repository to your PC
5. Compile iboot_pc and add to PATH
6. Set up permissions for iboot_pc through:
> * connect the device that will be flashed with software
> * in console execute `ls /dev`
> * locate the port your device is connected to (eg. ttyACM0)
> * execute the following command in console to find which group the port belongs to `stat /dev/ttyACM0` (in this case the group is uucp)
> * add your user to the permission group (this step will vary depending on your system, for example on archlinux you would need to execute the following command `sudo gpasswd -a YOURUSER uucp`)
7. Compile firmware with the feature corresponding to your flight controller selected as default in Cargo.toml
8. Execute `cargo run -r` and connect the device to the PC for flashing