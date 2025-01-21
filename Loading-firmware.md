## Follow these 8 easy steps to flash the bootloader and firmware to the new device

1. Download iboot_pc to your PC
2. Compile iboot_pc and add to PATH
3. set up permissions for iboot_pc through:
> * connect the device that will be flashed with software
> * in console execute `ls /dev`
> * locate the port your device is connected to (eg. ttyACM0)
> * execute the following command in console, to find which group the port belongs to `stat /dev/ttyACM0`
> * add your user to the permission group (this step will vary depending on your system, for example on archlinux you would need to execute the following command `sudo gpasswd -a YOURUSER uucp`)
4. git clone the iboot repository and compile for the specified drone configuration by enabling the correct feature in Cargo.toml
5. Generate a binary file with `cargo objcopy --release -- -O binary iboot.bin` 
5. Erase flash memory from the device and load iboot.bin through stm32cubeprogrammer
6. Compile firmware with correct config selected in Cargo.toml
7. Execute `cargo run -r` and connect the device to the PC for flashing