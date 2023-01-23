One peculiarity of the original Disk II is that the layout of the address and data pins of the P5 ROM (which contains the firmware code) do not match the nominal pin ordering as shown in the 6309 datasheet. This means that if you pull the chip and dump it as a "standard" 6309 you won't get valid 6502 code, it will be scrambled. Some of the dumps found out on the internet are scrambled in this manner, while some are dumped as proper code. ([These ones](https://mirrors.apple2.org.za/Apple%20II%20Documentation%20Project/Interface%20Cards/Disk%20Drive%20Controllers/Apple%20Disk%20II%20Interface%20Card/ROM%20Images/) are proper code.)

While converting the Disk II circuit to use an EPROM (or EEPROM) to hold the firmware instead, I designed it to use the EPROMs nominal pin ordering. Therefore it needs the proper, unscrambled, P5 firmware burnt to it.

Unfortunately my conversion also left some of the routing in a broken state, namely connecting the data bus between P5 and the 74LS323 shift register. In order to make revision 0 of my card work, you must cut all 8 data lines going to the '323 and reconnect them in the correct order.

Cut all 8 lines as shown here on the back of the card:
![cut](https://user-images.githubusercontent.com/149551/196912035-40037c50-85e6-4b0c-ba0b-bb9f9cdc2413.png)

And reconnect the data lines by soldering wires (wire-wrapping or magnet wire is recommended) to reconnect the data lines:
![reconnect](https://user-images.githubusercontent.com/149551/196912062-a656f21d-837d-4a25-8d3b-2a480d43e4e4.png)
