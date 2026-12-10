---
title: "K75 Keyboard"
github: "https://github.com/Cherrytree56567/K75"
description: "A simple RGB Keyboard with opensource QMK firmware with hotswap switches."
created_at: "2026-12-08"
total_time: "2h 25m"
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
