# Handheld Gaming Console

This is a versatile, feature-packed portable computer, which can be used as a handheld gaming console/portable computer, or a normal desktop computer as well.

<img width="1044" height="590" alt="3d_PCB" src="https://github.com/user-attachments/assets/38a98642-d2a4-4236-8910-1473722c3999" />


## Specs

- Luckfox Core3566 Module, 4gb DDR4, quad-core CPU, built-in Wifi and Bluetooth
- 7" 800x480 touchscreen
- Arrow keys, A/B/X/Y, Select/Start, R1/R2/R3, L1/L2/L3, dual analog joysticks
- 3x USB-A 2.0, 1x USB-C (for charging and flashing only), 1x Headphone Jack, 1x HDMI port, 1x MicroSD Card slot
- Built-in 3w Speaker, Automatically mutes speaker and switches to headphone jack when headphones detected
- 7000mAh battery, with the console supporting 45w USB PD charging 
- Space for heatsink in enclosure, as well as a port for an optional 5v active cooling fan
- Lots of cool things like a dedicated switch to switch the chip to recovery mode and pin headers for debugging or modding

## Why I Made It

Well I always liked handheld gaming consoles, and I really wanted to play PSP games, except I ran into 2 main issues on my R36s: The performance wasn't good enough for PSP, and the games felt cramped on it's small screen. So I set out to fix those issues with this project, but gradually added more and more features which I thought would be cool until it turned out like this.

## Current Status

- [x] All Schematics
- [x] PCB layout and routed
- [x] Gerber and BOM/CSV
- [x] First prototype ordered
- [ ] Order and solder through-hole battery conn. and some headers
- [ ] Order and plug in Core3566 module, display, joysticks, battery, MicroSD card, and others
- [ ] First power on and hardware test
- [ ] Write/control firmware and set up Linux or Android
- [ ] Design 3D case

* I spent a lot of time confirming that all the PCB designs are correct and used AI to also check, but I can't guarantee that it works reliably until the board arrives and I can test it

## Hardware Overview

This is built around a Luckfox Core3566 compute module, connected to the main board through two 100-pin Hirose DF40 connectors. The Core3566 provides the CPU (quad-core Cortex A55@1.8GHz), GPU (Mali G52 2EE), RAM (2gb or 4gb DDR4@3700mhz), display output, USB interfaces, audio interfaces, boot/recovery signals, and GPIO used by the rest of the system. The module also has an optional 32gb emmc flash, which can be used simultaneously with the SD card slot, but to save costs for this design I'll be using just the sd card slot.

The built in screen uses a 15 pin MIPI-DSI connector intended for the Luckfox 7" 800×480 touchscreen. MIPI-DSI is routed as differential pairs from the Core3566 connector to the display connector, with the display powered from the board’s 5V rail. The screen is planned to be mounted to the future 3d-printed case rather than directly to the PCB, so there is space for the heatsink and fan of the compute module underneath.

An onboard RP2040 microcontroller chip is present for the physical gamepad controls separate from the compute module. It is connected to the two analog joysticks,  d-pad, face buttons, trigger buttons, start/select buttons, and joystick push/L3/R3. It connects with the Core3566 over USB, which makes the controls appear as a normal game controller over USB, simplifying things and keeping it completely isolated.

I've added a USB hub so the console has 3 USB-A 2.0 ports, for peripherals and low-power charging. There's also a seperate USB-C connector for 45w PD charging and flashing the compute module. I've also added a UART debug pin header and a button to switch to recovery/flashing mode.

Power for power there is a 2-series lithium-ion battery system pack with a 7.4 V nominal, 8.4 V fully charged 2S pack. The ideal battery pack is a 2S2P 18650 one, i.e., four cells arranged as two parallel cell groups in series. PD is negotiated by an STUSB4500, and a BQ25798 charger/power path controller manages charging and powers the console while external power is connected. The battery interface includes an XT30 male power connector plug and a separate built-in 10 kΩ NTC temperature-sensor connection so the charger can detect an unsafe battery temperature, although usage of that is optional. To save costs, in my build I've chosen a battery without it.

The console supports both a built-in 8ohm ~3W speaker driven by a MAX98357 amplifier and any standard headphones through a 3.5mm headphone jack. The design should automatically route audio away from the speakers to the jack when it detects headphones being plugged in.

You can add active cooling via a 2 pin 5v fan header, although the fan should draw no more than 0.2A or it may not work. My design/3d enclosure does NOT have a fan as the device should function fine without it, but all the circuits and whatnot are ready for the fan.

There is a power switch (SW19) for the main power rail, and SW1 switches the USB ports from normal use to giving the USB-C port OTG capability, but disabling the 3 USB-A ports. SW2 is a button which pulls nRPIBOOT low, which puts the Core3566 module into a recovery/flash mode. SW3 resets/restarts the RP2040 microcontroller. SW4 is for the RP2040's BOOTSEL, letting you flash it's firmware.

The PCB itself is four layers. The two internal layers are both ground planes, to give low impedance return paths and help isolate/stabilize sensitive, fast signals such as MIPI-DSI, HDMI, USB, and prevent interference from stuff like switching power circuits. Traces requiring differential pairs were routed adequately. There are also some copper fills regions, such as for 5V.

## Design Process

I started off with the intention of building a handheld gaming console which was a bit more powerful than the R36s, so it could play PSP games smoothly, and had a larger screen so you could enjoy the games more. From a prior project in which I tried having the raw chip itself on the board (Allwinner V3s), I realized that that made the board unnescarily expensive, and also significantly limited how powerful you could make it unless you're willing to pay even more for dense BGA assembly and routing and whatnot, so I decided in using a LuckFox Core3566 compute module, which is decently powerful and simply snaps on to the board. I had a few other wishes for this console as well, such as being touchscreen so you can comfortably use it for other things such as watching YouTube or surfing the web, for it to have built-in wireless which also supports bluetooth headphones, and for it to have native display output and ports to plug in a keyboard and mouse. I started working on the schematics of it, and many times I thought that I was finally done but AI kept on finding issues with the wiring or conflicting pinouts or issues with the symbol or footprint and so on, but eventually I got the schematics golden. After placing and arranging all the components I tried using Quilter AI for autorouting the PCB, but it kept on repeatedly failing, so I decided to route the PCB myself. Eventually that got finished, and I moved on to finalizing the exact parts for manufacturing/ordering the board, and also got AI to search for some time to find components which were classified as either Basic or Extended Promoted in LCSC, to minimize assembly costs. To further reduce the costs, I applied for a sponsorship from JLCPCB, which they did successfully give a $350 discount for. The PCB itself has been ordered, but is yet to arrive. Nothing else has been ordered yet.

## Repository Layout

_Design Files_ > All KiCad files along with custom footprints and symbols

_Manufacturing Files_ > Gerber, BOM* and CPL
*BOM excludes some easy to solder parts from the assembly to save on extended component costs, those are included in _parts-to-buy-and-hand-solder.csv_

_Pictures_ > Pictures of all schematic pages + Renders of the PCB, as well as pictures of the PCB in the editor

_Cost_BOM.csv_ > Not the manfuacturing BOM, but rather all the parts/components with their prices and purchase links if applicable.

### *Manufacturing Notes*

When ordering the PCB, I chose green silkscreen, standard assembly time, and importantly, I specified the stackup to JLC04161H-7628. For extra stability, select ±10% impedance control, although I believe that at the current speeds of the signals the board should still operate fine. You also need to make sure to select Epoxy Filled & Capped vias, otherwise the board will most likely be broken of nonfunctional. 

## How to Build

- In the manufacturing folder, download the gerber, bom, and cpl files, and upload to the manufacturer (I used JLCPCB)
- Select specify stackup and choose JLC04161H-7628, impedance control is recommended but I didn't choose it
- Select epoxy filled and capped vias
- Select economic one-side assembly, and proceed to upload the bom and cpl
- Buy and solder all components in parts-to-buy-and-hand-solder.csv. The designators are included on the csv, so you should know where to solder them.
- Plug in all the components, such as the screen, battery, speaker, joysticks, etc.


## Software

To get gaming, not done in this projects current state though I will update this, you need to:
- Configure linux for the Core3566
- Configure drivers and device trees for the display, USB, audio, power and others
- Program the RP2040 to read the buttons and joysticks and communicate with linux
- Configure boot, shutdown/sleep, battery monitoring, temp (or cooling if you add a fan) and power management
- Integrate emulators, gamepad support and a game launcher

## AI Use

I used several AIs (spread across ChatGPT, Claude, Qwen, GLM, Gemini and DeepSeek to make free tier usable) to review/check the schematics for architectural or symbol/footprint issues in depth, and also review the PCB for issues related to noise, interference or inadequate trace thickness. 

## Current Limitations

No firmware or software has been made for it as of now due to time constraints, and I've just started making a basic enclosure

