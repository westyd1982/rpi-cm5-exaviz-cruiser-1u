# rpi-cm5-exaviz-cruiser-1u
Putting an Exaviz Cruiser board with a Raspberry Pi CM5 in a 1U case creates a powerful but low power 24/7 server.

The Raspberry Pi Compute Module 5 allows you to build a very capable server that has a lower 24/7 power draw than an Intel based system. The Exaviz Cruiser board brings the power of the Raspberry Pi Compute Module 5 to a useful set of tools including on-board SATA ports and hard drive power, a manageable 4 or 8 port switch (with or without Power Over Ethernet), and 2.5Gb ethernet. It runs Raspberry Pi’s version of Debian Linux, so you are in control of everything.

I’ve built a number of 1U servers using the earlier CM4 IO Board, a small 1U case, a SATA card, cabling, and a large multi-terabyte 3.5” hard drive for storage of backups and media. The Exaviz Cruiser simplifies this setup and provides more options and the much faster CM5.

My most recent build uses the Exaviz Cuiser Keel in a 1U case with a 4TB 3.5” hard drive to serve as a Jellyfin media server and an Omada Controller (run in Docker) to manage two tp-link Omada WiFi access points and a tp-link managed POE switch. I bought the Cruiser Keel before my application came along. The full Cruiser with the POE switch would have been a better option for my application in that I could have reduced the hardware in my server rack as I wouldn’t have needed a separate POE switch for the access points and other network equipment.

<img width="4032" height="3024" alt="IMG_1310" src="https://github.com/user-attachments/assets/4018979e-a25b-4d48-9ed6-03cab9f2a5a9" />

<b>The Build</b>

The Rackchoice 1U Compact mini-ITX Chassis makes a great case to mount a single 3.5” hard drive and the Cruiser board. Common applications include media servers and backup servers. Mounting the Exaviz Cruiser in this case requires 3D printing a base plate that attaches to the mini-ITX mounting points and provides the proper standoff height and positioning to align with the IO opening in the case. I also printed an IO cover and a cover for the power supply opening in the case. It doesn’t matter what you use for 3d printing filament. I used some old PLA I am trying to use up. PETG would work well too.

<img width="4032" height="3024" alt="IMG_1311" src="https://github.com/user-attachments/assets/1393d387-0a37-4c5b-8e65-58601ba41c05" />

To mount the Cruiser board to the base plate I used a m2.5 tap to cut threads into the four standoffs and mounted the Cruiser board with nylon m2.5 screws. The base plate mounts to the case with just the two mounting points in the middle of the case. The IO cover plate mounts to two screw points on either side of the IO cutout. It holds the Cruiser board down along the IO cutout edge. I also drilled and tapped three holes in the power supply cover and mounted it with m2.5 nylon screws (hint: use a 1/16” drill not a 2mm drill for the holes that will be tapped - the nylon screws fit tighter).

The case comes with an IO panel on the front. The new version has a USB C and two USB 3 ports. These aren’t usable with the Exaviz Cruiser. The case also has three LEDs and two buttons. I connected the power LED to pins 1 and 2 of the J3 System Header and the power button to pins 3 and 4 (see https://exa-pedia.com/docs/cruiser/hardware-interface/).

The case also comes with two cooling fans. They are very loud. I replaced them with a single Noctua fan and connected it to the J20 case fan header on the Cruiser board. It runs at full speed, but is a lot quieter. I also added an active CPU cooling fan connected to the J19 CPU fan header.

For my application, I mounted a Raspberry Pi Compute Module 5, 4GB RAM, Lite - CM5004000 to the Cruiser board. I used a Samsung 256 GB NVME SSD as the drive for the base OS and associated software, and have a 4TB Seagate Iron Wolf NAS drive for large file storage.

The system is powered from a 24V power supply connected to the barrel jack on the Cruiser board.


<b>Partial Shopping List</b>

Rackchoice 1U Compact Server/Desktop mini-ITX Chassis - 9.84" Depth,Supports Mini-ITX Motherboard, Type-C & USB3.0, Black - https://www.amazon.com/dp/B0B3MG34D1

StarTech 12in Molex LP4 Power Extension Cable (LP4POWEXT12) - https://www.amazon.com/dp/B00H91B980

Noctua NF-A4x20 PWM, High-Performance Quiet Fan 40mm - https://www.amazon.com/dp/B071W93333

Drill America - POUM2.5X.45 m2.5 x .45 Tap and 2.05mm Drill Bit Kit, POU Series - https://www.amazon.com/dp/B071HQG8SP

White Nylon Machine Screw and Stand-off Set – M2.5 Thread - https://www.adafruit.com/product/3658

Raspberry Pi Compute Module 5, 4GB RAM, Lite - CM5004000 - https://www.pishop.us/product/raspberry-pi-compute-module-5-4gb-ram-lite-cm5004000/

Active Cooler for Raspberry Pi CM5 - https://www.pishop.us/product/active-cooler-for-raspberry-pi-cm5/

MZ-ALQ256B 256GB M.2 2242 Nvme Pcie GEN3 X4 SSD 22mm x 42mm Solid State Drive (OEM) - https://www.amazon.com/dp/B0CQKN4S6T

MAIWO Screws Kit for M.2 SSD Mounting on External Enclosure, Silicone Plug Rubber Fastener for Fixing M.2 NVMe SATA mSATA AHCI 12+16pin MacBook SSD into Reader Adapter Case (10PCS) - https://www.amazon.com/dp/B0FRFF1WXL
