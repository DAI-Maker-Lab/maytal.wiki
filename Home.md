# Installation

You will need to open up the enclosure to install the SIM and plug in the battery before installation. Plugging in the battery is simple and quick, and should not be done until right before installing the device. The SIM card is a little trickier and you'll probably want to do it on a desk or other controlled environment.

## Installing the SIM card

* Remove the screws attaching the enclosure to the solar panel mount and remove the enclosure cover.
* You'll need to remove the antenna in order to lift the board enough to get the SIM card in. Unscrew the antenna and then the antenna nut (A) outside the enclosure and remove the washers and put them aside. Pull the antenna jack into the enclosure, taking care not to disconnect the antenna from the PCB at the connector (B). If you do disconnect it (it's easy to do), position the antenna connector on top of the PCB connector and gently press. It should click into place. Don't force it too hard, because it's easy to bend the flanges of the connector.

![Antenna nut](https://github.com/DAI-Maker-Lab/maytal/blob/master/photos/antenna.jpg)

* There are four mounting holes to screw the PCB to the enclosure, but because space is so tight in there, I can't manage to get screws into two of them. We'll fix that in a later iteration; for now just remove the two screws that _are_ there.

![Unscrewing the PCB mount](https://github.com/DAI-Maker-Lab/maytal/blob/master/photos/unscrew.jpg)

* The SIM slot is on the bottom of the PCB. It works like the SIM holders in old Nokia phones; slide it toward the hinge to unlock it and fold the cover out. Place the new SIM card into the cover, fold it back into place, and slide the cover away from the hinge to lock.

![SIM slot](https://github.com/DAI-Maker-Lab/maytal/blob/master/photos/sim.jpg)

* Replace the PCB and re-screw it to the enclosure.
* Replace the antenna connector and replace the washers, nut, and antenna.

Note that there is a rainbow-colored six-wire cable inside the enclosure, one end of which is not connected to anything. This is intentional; it is an FTDI programming cable (black == GND and red == DTR) connected to the Arduino so that any future firmware revisions can be made without having to unscrew the board again. Make sure the disconnected end is on the front-facing side of the board when you re-secure the PCB so you can get at it later.

## Installing the unit

* When you are ready to install, plug the battery into the jack labeled BATT as shown.

![Plugging in the battery](https://github.com/DAI-Maker-Lab/maytal/blob/master/photos/battery.jpg)

* Reattach the enclosure cover and solar panel mount. There is no one "correct" orientation of the enclosure to the panel mount; attach it in whatever orientation seems most likely to allow you to connect the transducer to the pipe (the cable is fairly short). 
* The pressure transducer is a 1/4" fitting that I think can go into the existing pressure gauge fitting (or a tee, so that the original gauge can also remain attached, which seems wise).
* The U-bolts on the panel mount should allow you to securely attach the unit to the pipe or perhaps the security cage.
* Once installed, check [http://data.sparkfun.com/maytal](http://data.sparkfun.com/maytal) for readings. The first reading should register within a minute or two of the installation. Timestamps are in UTC (Jakarta time -7 hours).