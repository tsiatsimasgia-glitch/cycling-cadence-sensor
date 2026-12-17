# Project Journal: Smart Dual-Band Cycling Cadence Sensor

**Total Time Logged:** 9 hours across 4 entries

---

## Entry 1: Finding the parts sketching it out and looking at the problems
**Date:** October 29, 2026 | **Time:** 2.5 hours

Kicking off the hardware. I am officially starting my cadence sensor project for Forge today. The main goal is to build a reliable sensor for my bike to help with my triathlon training, but I have a very specific technical hurdle. I need it to talk to my phone or Chromebook over Bluetooth while simultaneously streaming data to my sports watch over ANT+. Figuring out the hardware was a bit of a puzzle. A standard ESP32 or a regular Raspberry Pi Pico won't cut it because they do not have the native radio hardware required for ANT+. After digging through some specs, I decided to go with the Seeed Studio XIAO nRF52840. It uses a Nordic chip that can actually handle both wireless protocols at the exact same time, and it is small enough that it won't throw off the balance of my bike pedal crank. For the actual data collection, I will be pairing it with a small magnetic Hall effect sensor. Developing this on a Chromebook adds another layer of constraint since I cannot easily install heavy desktop IDEs. I am structuring my entire workflow around cloud tools to bypass this. I will be simulating the circuit layout on Wokwi first, and then I will write and flash the code using the Arduino web editor directly from my browser. Right now, the biggest thing on my mind is power management. I want to run this off a tiny CR2032 coin cell battery to keep the build lightweight. That means I will need to figure out how to write code that automatically forces the microcontroller into a low-power deep sleep state whenever the pedals stop moving, otherwise the battery will drain in a couple of hours.

![Seeed Studio XIAO nRF52840 Pinout](image.webp)

---

## Entry 2: Worked on the code and simulated the hardware using wokwi
**Date:** October 30, 2026 | **Time:** 2 hours

Today I made the code and tried out my project in Wokwi for the first time. It took me a few tries to get it right because it was having random RPM spikes and was outputting wrong numbers, but in the end everything works. Also I updated my GitHub repo. Here is my simulated project: [https://wokwi.com/projects/479314929800269825](https://wokwi.com/projects/479314929800269825)

![Wokwi Bike Cadence Sensor Simulation](download%20(3).jpeg)

---

## Entry 3: GitHub repo readme update
**Date:** October 30, 2026 | **Time:** 2.5 hours

Today I found all the parts I needed and carefully picked them out. Moreover I added direct links to my GitHub repo for all the materials with the links to the shop with prices as well as my simulated hardware project on Wokwi.

![GitHub Repository README and BOM](Screenshot%202026-12-17%203.17.39%20PM.png)

---

## Entry 4: Created an app for the sensor
**Date:** October 30, 2026 | **Time:** 2 hours

I created an HTML app that connects to the board through Bluetooth Low Energy (BLE) and shows you real-time cadence as well as average and max cadence.

![BLE Cadence Web App](Screenshot%202026-10-30%204.43.23%20PM.png)
