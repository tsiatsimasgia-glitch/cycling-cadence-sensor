---
title: "Smart Dual-Band (ANT+/BLE) Cycling Cadence Sensor"
github: "https://github.com/tsiatsimasgia-glitch/cycling-cadence-sensor"
description: "A low-cost, open-source cycling cadence sensor using the nRF52840 to stream real-time RPM data to sports watches and training apps simultaneously.\nedit\n"
created_at: "2026-12-17"
total_time: "9h"
---

# December 17, 2026: Finding the parts sketching it out looking at the problems
<!-- fabricate:entry 6666 -->

Devlog Entry 1: Kicking off the hardware I am officially starting my cadence sensor project for Forge today. The main goal is to build a reliable sensor for my bike to help with my triathlon training, but I have a very specific technical hurdle. I need it to talk to my phone or Chromebook over Bluetooth while simultaneously streaming data to my sports watch over ANT+. Figuring out the hardware was a bit of a puzzle. A standard ESP32 or a regular Raspberry Pi Pico won't cut it because they do not have the native radio hardware required for ANT+. After digging through some specs, I decided to go with the Seeed Studio XIAO nRF52840. It uses a Nordic chip that can actually handle both wireless protocols at the exact same time, and it is small enough that it won't throw off the balance of my bike pedal crank. For the actual data collection, I will be pairing it with a small magnetic Hall effect sensor. Developing this on a Chromebook adds another layer of constraint since I cannot easily install heavy desktop IDEs. I am structuring my entire workflow around cloud tools to bypass this. I will be simulating the circuit layout on Wokwi first, and then I will write and flash the code using the Arduino web editor directly from my browser. Right now, the biggest thing on my mind is power management. I want to run this off a tiny CR2032 coin cell battery to keep the build lightweight. That means I will need to figure out how to write code that automatically forces the microcontroller into a low-power deep sleep state whenever the pedals stop moving, otherwise the battery will drain in a couple of hours.

![](https://fabricate.hackclub-assets.com/f5ce4d2e53763b6c6f6b76c2bd896b3837338af1e36191692916a7fe89925e06/image-jpeg/download.jpeg)

**Total time spent: 2h 30m**

# December 17, 2026 (entry 2): Worked on the code and simulated the hardware using wokwi
<!-- fabricate:entry 6667 -->

Today i wrote the code and tried out my project in Wokwi for the first time it took me a few tries to get it right because it was having random rpm spikes and was outputting wrong numbers but in the end everything works. Also I updated my GitHub repo. Here is my simulated project: https://wokwi.com/projects/479314929800269825

![](https://fabricate.hackclub-assets.com/e4ad89dd1684b0141aab59e86865d863fa148b9790d4c42b84e31031f0d40436/image-png/Screenshot%202026-10-30%204.43.23%20PM.png)

**Total time spent: 2h**

# December 17, 2026 (entry 3): GitHub repo readme update
<!-- fabricate:entry 6668 -->

Today I found all the parts I needed and carefully picked them out. Moreover I added direct links to my GitHub repo for all the materials with the links to the shop with prices as well as my simulated hardware project on wokwi

![](https://fabricate.hackclub-assets.com/37b6dab97b988c8d1057ce249d55df4a4f43210ac8af1b6ab64d06231d4b102c/image-png/Screenshot%202026-12-17%203.06.27%20PM.png)

**Total time spent: 2h 30m**

# December 17, 2026 (entry 4): Created an app for the sensor
<!-- fabricate:entry 6669 -->

I created an html app that connects to the board through Bluetooth Low Energy (BLE) and shows you real time cadence as well.

![](https://fabricate.hackclub-assets.com/c3ec3d1e1edebd38662ea5096381b25795f2964b3300a84c1219cc273f0c55a8/image-png/image.png)
as average and max cadence

**Total time spent: 2h**
