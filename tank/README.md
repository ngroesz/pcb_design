# Tank PCBs.
Printed circuit board designs for the laser-tag robot tank. The [Laser Tag Robot
Tank](https://github.com/ngroesz/laser_tag_robot_tank) contains the software for
this project and also most of the documentation.

## Manufacture
I have used OSH Park for all of my boards. They are a local company that I've
long supported but I'm sure that there are cheaper options out there,
particularly if turnaround time isn't a huge concern. If you want to order my
designs straight from OSH Park, you can access
[my shared projects](https://oshpark.com/profiles/miar_labs) directly.

OSH Park takes KiCad files directly. Other manufacturers might require seperate
gerber and drill files.

## A note on the Pixart camera
Besides the Pixart camera, all of the hardware for this project should be
available for purchase from such as Digikey, etc.

The turret board requires a Pixart camera. Others pioneered the reusage of this
module and plenty of documentation exists on the Internet. The camera modules
are sourced from Wii Remotes, which can still (as of 2021) be sourced from eBay
for fairly cheap. Search for "Wii Remote For Parts". They can be found
individually or in lots, they shouldn't be much more than $5/controller. Make
sure they are original Wii Remotes, not third-party copies nor "Wii Motion
Plus". The camera module is fairly easy to desolder, though take care to not
pull the contacts from the module when removing from the board. There are a
couple other cool bits on a Wii Remote board, including a vibration motor and
a beefy capacitor. These days, though I tend to just pull the camera module
and throw away the rest.

## Acknowledgements
Circuit board designs done in [KiCad](https://www.kicad.org/).

Circuit boards manufactured through [OSH Park](https://oshpark.com/).
