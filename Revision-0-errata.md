One peculiarity of the original Disk II is that the layout of the address and data pins of the P5 ROM (which contains the firmware code) do not match the nominal pin ordering as shown in the 6309 datasheet. This means that if you pull the chip and dump it as a "standard" 6309 you won't get valid 6502 code, it will be scrambled. Some of the dumps found out on the internet are scrambled in this manner, while some are dumped as proper code. ([These ones](https://mirrors.apple2.org.za/Apple%20II%20Documentation%20Project/Interface%20Cards/Disk%20Drive%20Controllers/Apple%20Disk%20II%20Interface%20Card/ROM%20Images/) are proper code.)

While converting the Disk II circuit to use an EPROM (or EEPROM) to hold the firmware instead, I designed it to use the EPROMs nominal pin ordering. Therefore it needs the proper, unscrambled, P5 firmware burnt to it.

Unfortunately my conversion also left some of the routing in a broken state, namely the connection of the data bus between P5 and the 74LS323 shift register. In order to make revision 0 of my card work, you must cut all 8 data lines going to the '323 and reconnect them in the correct order.

Cut all 8 lines as shown here on the back of the card:
![cut](https://github.com/btb/DiskII/assets/149551/0480c5c5-98f8-4082-8b65-16e9c0f620df)

And reconnect all 8 of the data lines by soldering short bodge wires:
![reconnect](https://github.com/btb/DiskII/assets/149551/d717cc37-af91-44bb-be4d-2574c2baaf3b)
