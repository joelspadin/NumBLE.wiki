## Parts

See the [Bill of Materials](Bill-of-Materials) page for a list of required parts and hardware.

The [releases page](https://github.com/joelspadin/NumBLE/releases/latest) has a "gerber.zip" file that you can send to the PCB fab of your choice to manufacture the PCB. If you want to add the optional fuel gauge, you should also order a stencil for the bottom of the PCB.

## PCB

You will need the following tools:

* Soldering iron
* Solder
* Solder wick (for removing solder when you inevitably bridge pins on the USB connector)
* Tweezers (for holding small parts in place)

The optional fuel gauge has an underside pad which cannot be soldered with an iron. If you want to add it, you will also need:

* Hot air rework station, reflow oven, or hot plate
* Solder paste

I also highly recommend using a microscope, since it makes soldering small parts much easier, and it is difficult to determine the correct orientation for some parts otherwise. I use an [AmScope SM-4NTP](https://www.amscope.com/7x-45x-simul-focal-stereo-lockable-zoom-microscope-on-dual-arm-boom-stand.html) with [Barlow lens](https://www.amscope.com/0-7x-barlow-lens-for-sm-stereo-microscopes-48mm.html) and [LED ring light](https://www.amscope.com/white-adjustable-144-led-ring-light-illuminator-for-stereo-microscope-camera.html). It is massive and overkill unless you solder lots of things. There are many [less expensive options](https://www.amscope.com/10x-20x-led-binocular-stereo-microscope-boom-arm-with-gooseneck-light.html) available.

Download the "interactive-bom.html" file from the [latest release](https://github.com/joelspadin/NumBLE/releases/latest). This shows all the parts and where to solder them to the PCB. If you don't have a PCB holder, you should solder the entire bottom side before adding the few components on the top, as the switches will prevent the PCB from sitting flat.

## Plate

The [releases page](https://github.com/joelspadin/NumBLE/releases/latest) has a DXF file which you can send to a laser cutting service such as [SendCutSend](https://sendcutsend.com) or [LaserBoost](https://www.laserboost.com) to manufacture the plate. You can use any material so long as it is 1.5-1.6 mm thick.

## Case

The [releases page](https://github.com/joelspadin/NumBLE/releases/latest) has STL files for the top and bottom halves of the case. 3D print them in your material of choice.

## Assembly

### Case Top

Glue magnets into the shallow holes. Make sure all the magnets are oriented the same direction. Depending on your plate material and infill settings, you may not need to use all nine magnets.

![Top assembly](https://github.com/joelspadin/NumBLE/raw/main/case/renders/Assembly-Top.gif)

### Case Bottom

1. Using a soldering iron set to low heat, press heat set inserts into the four, deep holes in the case bottom. (You can buy special tips like [this one for Hakko irons](https://www.adafruit.com/product/4239) to make this easier.)
2. Glue magnets into the shallow holes. Make sure the magnets are oriented so the two halves of the case attract each other.

![Bottom assembly](https://github.com/joelspadin/NumBLE/raw/main/case/renders/Assembly-Bottom.gif)

3. Flip the case over and attach the bumpons.

![Bumpon assembly](https://github.com/joelspadin/NumBLE/raw/main/case/renders/Assembly-Bumpons.gif)

### PCB, Plate, and Switches

1. If using the 21 or 22-key layouts, attach 2U stabilizers to the PCB.
2. Place the plate over the PCB.
3. Place switches into the plate and PCB.
4. If not using hot-swap sockets, solder the switches into the PCB.

![PCB, plate, and switch assembly](https://github.com/joelspadin/NumBLE/raw/main/case/renders/Assembly-Switches.gif)

### Final Assembly

1. Connect the battery to the PCB, then place the battery in the battery compartment. You can tape the battery to the case or place some foam between the battery and PCB to keep the battery from moving around.
2. Place the plate onto the case bottom. The USB port sticks out a bit, so you will need put that side in first.
3. Align the plate to the threaded inserts in the case bottom and bolt them together.
4. Add the case top.

![Final assembly](https://github.com/joelspadin/NumBLE/raw/main/case/renders/Assembly-Final.gif)
