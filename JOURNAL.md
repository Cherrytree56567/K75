---
title: "K75 Keyboard"
github: "https://github.com/Cherrytree56567/K75"
description: "A simple RGB Keyboard with opensource QMK firmware with hotswap switches."
created_at: "2026-12-08"
total_time: "19h 55m"
---

# December 8, 2026: Schematic - Made the Switches + Diodes
<!-- fabricate:entry 5174 -->

I really wanted to build a keyboard since the last keyboard I made took like 2 years for me to actually build, and in the end it didn't work. I'm not sure if that was due to one of the components getting fried, or if I just something wrong, so I decided to retry. This time, I already have all the switches, key caps, hot-swap switches, stabilizers and dampening foam so all I need is a board. This time, I decided to add RGB and not add a really confusing USB hub to it for no reason. I haven't made a keyboard in a long time, so I just ended up watching the first few mins of the Scotto Keebs tutorial and then making my own.

![](https://fabricate.hackclub-assets.com/d9fe722a7a76639e064f91f78c2cdbb6e7110f5b2664c57a3075083a3199f8bb/video-mp4/original-793105075edf649c47379acd2cf1e775.mp4)

Timelapse: https://lapse.hackclub.com/timelapse/slOM96LTSgwm

**Total time spent: 25m**

# December 9, 2026: Schematic - Added the RGB LEDs
<!-- fabricate:entry 5571 -->

So, I had no idea abt how to design these leds and how to even power them, so I asked around slack, and this is what I learnt:
 - USB Type-C provides 5V1A by default, but more can be requested if you use USB PD, but it'll make things waay more complicated.
 - Since the LED's need 5V, they can be connected directly to the Type C port, and then a voltage transformer can be used to step down 5V to 3V3 for the RPI 2040.
 - Even though the LED's will require more than 1A (abt 2A to 4A) at max brightness, it prob won't need more than 1A since its pretty bright even at 1A.

So far tho, I've only added the LEDs to the Sheet and stuff which only took abt 30mins, but next, i'll be working on the MCU which is going to be really interesting. For the MCU, I'm going to use the RP2040 and I'm going to be following the [Forge Tutorial](https://forge.hackclub.com/home?guide=devboard).

Also, thanks to @/Cybdo, @/Aarav J and @/Jupiter who helped answer my hw questions.

Timelapse: https://lapse.hackclub.com/timelapse/xTIvvi1A_3i8

**Total time spent: 30m**

# December 10, 2026: Schematic - Fixing Labels + Designing MCU
<!-- fabricate:entry 5685 -->

Today, I was designing the MCU part of the keyboard, and while I was looking at the forge docs, I noticed that they were using these special boxed type of labels in KiCad (called global labels) and I was using the underlined labels, which I thought was just a newer version of those global labels. Turn out, they're not the same. So I had to go back and remove all the other labels and replace them with the global labels. I also learnt a lot from the Forge Tutorial:
 - An MCU consists of power, crystal, flash, decoupling, etc
 - An MCU needs to convert 5V power to 3V3 using a Voltage Regulator
 - The MCU uses decoupling capacitors to provide a steady stream of electricity for the 1V and 3V3 power
 - The Type-C port requires 5.1K pull down resistors to recieve power
 - Global Labels can be bi-directional

![](https://fabricate.hackclub-assets.com/b9100fd80e87e856a12cbd3085879beb3928be4afb3a9466075bc443139a06b4/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/k7P6-_z7SABA

**Total time spent: 42m**

# December 10, 2026 (entry 2): Schematic - Designing the MCU
<!-- fabricate:entry 5709 -->

So I continued following the Forge Tutorial, and while I was following it, KiCad was bugging out, so I restarted KiCad, but after a while, when I tried to stop the lapse, it stopped tracking since I had restarted KiCad, so I lost a bit of time. Anyways, I did finish off the MCU which wasn't too difficult, and I learnt that:
 - The RP2040 uses SPI which uses a master and slave system
 - The RP2040 doesn't have a built in flash nor a built in crystal
 - The flash chip uses SPI
 - Decoupling helps stabilise voltage
Anyways, next, I'll be adding haptic feedback to it and maybe I'll think of more things to add.

Timelapse: https://lapse.hackclub.com/timelapse/Lti9UN_dgyIt
Timelapse: https://lapse.hackclub.com/timelapse/Mk-XoKBebdBc

**Total time spent: 30m**

# December 10, 2026 (entry 3): Schematic - Fixing the schematic
<!-- fabricate:entry 5715 -->

So I just ran the ERC, and it give me a bunch of naming errors and stuff, so I decided to just go and fix those. I didn't really do too much and majority of the time was just dealing with ERC. I did decide to abandon the haptics thing, bc that would be waay too complicated and I added a button for RUN on the RP2040.

Timelapse: https://lapse.hackclub.com/timelapse/fddi6cPDqfAM

**Total time spent: 18m**

# December 11, 2026: Schematic - Finding Parts
<!-- fabricate:entry 5870 -->

I think the hardest part of making the keyboard, is actually just finding parts and stuff. For now, I just followed the Forge Tutorial and used 0402 for 0.1/1uF capacitors and 0603 for the 10uF capacitors. I also realised that its going to be very difficult to assign footprints to my renamed reference switches (it had names like `ESC` and stuff) so I just renamed them back to S1, S2, etc. I had to do the same for the diodes and leds. I also did a bit of research on leds, and I decided to get the SK6812 RGBW 3535 MINI leds, which are supposed to be pretty small and really bright. I had a few issues, like deciding weather I should use 0402 or 0603 for 15pF capacitors, but I figured out, that you need to use 0402, so I just ended up using that.

Timelapse: https://lapse.hackclub.com/timelapse/uXcGTin0PilT

**Total time spent: 36m**

# December 11, 2026 (entry 2): PCB - Placing + Routing Components
<!-- fabricate:entry 5881 -->

So, I started on the pcb side, and as I was importing everything into the PCB sheet, I noticed some warnings complaining about missing pins for the led part, and when I had a look, I noticed that the RGBW MINI and the MINI-E leds were different, so I just exported the RGBW MINI symbol and modified it to be pretty much the same symbol as the MINI-E one, and then replaced all the Mini-E ones. That seemed to work. After that tho, I had to place all the switches and route them, as well as the diodes. I got up to placing the first few leds, so hopefully tmrw, I'll be able to finish the leds off. This is probably going to be my longest devlog. Anyways, I also had to figure out which Unit each switch had to be. For this, I just ended up using some random ansi unit table which seemed to work well.

![](https://fabricate.hackclub-assets.com/074c1c383058098866f80e4d81a241eeb8bacf79954ca81c5e7f36c5e5dd9363/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/QI8BWSBI6tzX

**Total time spent: 1h 48m**

# December 12, 2026: PCB - Routing the LEDs - Part 1
<!-- fabricate:entry 6027 -->

Ok, so routing those LEDs took waaay too long. Also, near the start, I realised that the layout is sorta off, so I just asked claude what the best layout was, and it said that I should use 16U since mine is basically just a 75% keyboard. So I had to add an ins key and move the fn key all the way to the right (cursed, yes I know), but at least there is an fn key. I also had to add stabilisers and stuff. Then I got to routing the leds. I started by routing the ledout and 5V, and the gnd to each other. Then I later realised, that I dont need to route GND, since I'm going to use copper zones anyway, so I removed all those vias and stuff, and it became a lot easier. Im only done with the first two currently but Ill hopefully finish that off tomorrow.
![](https://fabricate.hackclub-assets.com/88ad996bd6e407da37e027cee27ad608f29fe57e937e4c10e22b01e6376540f5/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/bcmS3_38kOyg

**Total time spent: 2h 42m**

# December 13, 2026: PCB - Routing the LEDs - Part 2
<!-- fabricate:entry 6127 -->

## RP2040 Current Detection
So I was doing some research, and I found out that you could do current detection directly via the RP2040 instead of using a separate chip which would complicate things too much. The issue was that there were no tutorials or docs or any projs (that I could find) that did this. I had to just rely on Claude since it was able to find docs and stuff. I did finally figure out how to do it, but it took waay too long.
![](https://fabricate.hackclub-assets.com/0c9c9a5430e4c0771be49c699401db43f13c00e46207a67f6c55b35f0660f14d/image-png/image.png)

## Fixing the LED Sheet
I decided to give my schematic to claude to double check, since it was better than no checking (even if I dont trust claude to help) and it told me that I needed a 10uF capacitor between each 5V pin for each LED. I didn't believe it at first, but then it showed me some other projects on Blueprint which did do that, so I pretty much just copied them. I also realised that I needed a chip to convert 3V data to 5V, so I had to copy it from those keyboard projs as well.
![](https://fabricate.hackclub-assets.com/c5d972fb643a50bfceb849e7ef4e5a70912e8a73186478e8116dc4ad7c0965d1/image-png/image.png)

It turns out, that the data converter thing needs 5 different symbols (idk why), for GND and 5V and stuff. And it also needs a 330ohm resistor btw.

![](https://fabricate.hackclub-assets.com/59939d131e5459291ee6dd1dfa2305b1205f5a1df0bd01635ff9bbd4083a393e/image-png/image.png)
![](https://fabricate.hackclub-assets.com/30af199ffeaffa29085fcf4969ed1ecd7851a34faf7adc13eb556f5481ee7a35/image-png/image.png)

## Adding proper 5V power
After figuring out all that data conversion stuff, which took me waaay too long, I realised that I also needed a proper 5V decoupling thing, so I added a 10uF capacitor and a polyfuse in case the leds take up too much current. This part also took me waay too long.

![](https://fabricate.hackclub-assets.com/168a7566f43ce09c0fcd9562adc417101dc469030c71f4c300a28c242d9ab6df/image-png/image.png)

## Routing capacitors + leds
After all that, I had to place and route the capacitors (this took like half the time) as well as the leds. I did tidy it up a bit and move the labels around so you can see them instead of just having them cut off by something else. I also changed some footprints that were too small, and I had to rearrange the capacitors in the schematic since they were in the wrong place and it would've been confusing to just leave them there. There isn't much to say here since it was pretty repetitive.

![](https://fabricate.hackclub-assets.com/4e2064960d8a67167acb9872e505f3158d715297468801bffdde0e3d74e20058/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/Xa2x9cv1F_-Z

**Total time spent: 3h 12m**

# December 14, 2026: PCB - Finished PCB
<!-- fabricate:entry 6239 -->

Ok, so routing and placing those devboard components too waaay too long.

## Placing components
So I decided to start by placing the Type-C port on the very left and then take all the caps and resistors attached to the type-c port and place them near the type-c port. I also had a look at the Forge Docs, which told me to place the LDO's close to the Type-C port and the flash and crystal as close as possible to the RP2040 and to avoid using vias in the flash chip. Placing the components wasn't too bad, but I ended up moving them around anyway during the routing part since they weren't in the best position. Although you wouldnt know what the best position would be, if you were just placing it.

![](https://fabricate.hackclub-assets.com/358e05d19df6c37ee2477dca0da96f51ffd36ac759da06ff7f75ba3d097588e7/image-png/image.png)

## Routing Components
Routing those components was waay too difficult, and it took way long that I thought it would take. Before routing, I noticed that kicad had some warning about some pins not being used, and it allowed me to connect those to some other random pins (which probably shouldnt be connected) that weren't assigned, so I decided to just replace the symbol to a 16P type-c port instead of a 14P one, and it seemed to fix it. I think those extra ones were SBU1 and SBU 2 which are supposed to handle more complex things like DP and stuff. It took me quite a few tries of re-arranging before I got the perfect flash chip routing layout. The crystal was much easier however and I only moved it a couple of times to make space for other things. I left all the GND pads along, and just expected them to be connected when I do a filled zone, but I ended up a like 100 errors. Turns out, I need to have a via for each filled zone island. So I decided to add one for each, and all the errors went away, but putting those vias took a long time. I also added some rounded corners and some mounting holes, which I took from my old pcb design. Anyway, this is what I ended up with.

![](https://fabricate.hackclub-assets.com/8f9c202cb095374abf0715f9e17239c644319a88eda4cc3da74b21780ef44924/image-png/image.png)

Timelapse: https://lapse.hackclub.com/timelapse/Zha_a6sfj5tt
Timelapse: https://lapse.hackclub.com/timelapse/J20Wo8M9mKha

**Total time spent: 5h 18m**

# December 15, 2026: Cad - Making the Case
<!-- fabricate:entry 6347 -->

## Finding Parts
So I had no ideas on what parts to pick for certain components or sections of my pcb, and I was really worried about picking the wrong parts, so I decided to just ask claude for help to find some parts. It wasn't too difficult, but I ended up just putting the LCSC parts on the BOM, and pretty much all I have left was to add prices.

## Making the Case
Tbh, I really didn't know where to start on making the case, but I decided to just start by importing a 3d model of the pcb into OnShape and make a drawing of it, which I could use in a sketch to create the case. OnShape is not really meant for this type of stuff (I think) because it took me like an hour or so do just import it because I needed to manually remove a ton of lines using Affinity Designer and then use that in OnShape, and even then it was soo laggy. I ended up making a really simple case, and I'm just going to glue the top to the bottom part of the case.

Timelapse: https://lapse.hackclub.com/timelapse/OyfjNKCObPct
Timelapse: https://lapse.hackclub.com/timelapse/Kfy4gnT2pI47
Timelapse: https://lapse.hackclub.com/timelapse/1BicjJK6rcdQ

**Total time spent: 3h 54m**
