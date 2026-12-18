# K75 Keyboard
This is a complex 75% Hotswap Mechanical Keyboard with SK6812 RGBW MINI Lights with an RP2040 and QMK firmware.

## Case
It uses a simple case with a top cover that must be glued on or fused together using a soldering iron to merge both parts together. It intends to be slim and it contains a hole for the Type-C port as well as 0.5mm padding for the pcb and standoffs to allow the pcb to rest on the case without touching the bottom.
![](https://raw.githubusercontent.com/Cherrytree56567/K75/refs/heads/main/assets/cad.png)

## PCB
It contains 2 sheets for the schematic, one for the leds and one for everything else. The led sheet contains SK6812 RGBW MINI LEDs as well as a data converter which converts 3V3 data to 5V data for the leds, as well as a capacitor for each LED. The main sheet contains a RP2040 connected to the CC pins on the USB port as well as the LED and all the rows and cols of the hotswap switches. The pcb contains the main devboard components on the top left, with majority of the space taken up by switches and LEDs. Each key has its own diode, switch, LED and capacitor, however, the space key contains 3 leds since it is very long.
![](https://raw.githubusercontent.com/Cherrytree56567/K75/refs/heads/main/assets/schem.png)
![](https://raw.githubusercontent.com/Cherrytree56567/K75/refs/heads/main/assets/ledsheet.png)
![](https://raw.githubusercontent.com/Cherrytree56567/K75/refs/heads/main/assets/pcb.png)
![](https://raw.githubusercontent.com/Cherrytree56567/K75/refs/heads/main/assets/3dpcb.png)

## Renders
Here are some renders to show what the final keyboard should actually look like.
![](https://raw.githubusercontent.com/Cherrytree56567/K75/refs/heads/main/assets/3d1.png)
![](https://raw.githubusercontent.com/Cherrytree56567/K75/refs/heads/main/assets/3d2.png)