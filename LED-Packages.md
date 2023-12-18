SMD LEDs (Surface Mount Device) LEDs are some of the most miniature LEDs available. They are available in several standardized sizes.  

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/2383bcd5-a8e0-4b90-951f-abedf35ac62c)

Model: 0603 (1608 Metric) measures 1.6mm (L) x 0.8mm (W)
Model: 0805 (2012 Metric) measures 2mm (L) x 1.25mm (W)
Model: 1206 (3216 Metric) measures 3.2mm (L) x 1.6mm (W)

# Power Requirements

Power to the LEDs can be over a wide range, but limit the current to the devices to no more than 0.02A (20mA). More current through the LED will result in a slightly higher-intensity brightness. Our Dropping Resistor Chart below shows the different LED models and power supply voltage options and the necessary dropping resistor to achieve maximum intensity. The LEDs will function well from currents from 2mA to 20mA.

# Hooking Up The LED with Dropping Resistor

All LEDs require current limiting, without a current limiting mechanism, LEDs will usually burn out in under a second. Adding a simple resistor is one of the easiest ways to limit the current.

Our [Online LED Calculator](https://www.make-it.ca/led-dropping-resistor-calculator/) is an excellent way to calculator necessary dropping resistor values. The calculator allows for automatic calculation of the necessary current limiting resistor and power rating for operating your LED. We have precalculated common resistor values above for the LEDs, but you can use the calculator for custom voltage or current settings.

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/c55140b6-d92f-4338-aba1-dea4f2afcb34)

# SMD 0603 LEDs
Small LED Indicators

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/434f3498-54aa-4fc2-8688-7570330d834b)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/eeba7f9c-9f1c-4ba0-ad9f-cda79e94d95a)

SMD 0805 LEDs
Small LED Indicators

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/182c14f4-5228-48a7-91d2-618b44627d37)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/ad06efbd-94f2-448d-8833-706f6d7d40ed)

SMD 1206 LEDs
Small LED Indicators

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/b1380feb-7a75-4780-9d81-3ccf75bebaeb)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/314a296f-b7f0-444e-ae6e-32aac1c86725)

# How To Identify LED Terminals

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/755e0f59-5ba1-4947-ae76-d17f4b9367d6)

An LED has a positive (Anode) lead and a negative (Cathode) lead. The schematic symbol of the LED is similar to the diode except for two arrows pointing outwards. The Anode (+) is marked with a triangle, and the Cathode (-) is marked with a line.

The longer lead of an LED is generally the positive (Anode), while the shorter lead is the negative (cathode).

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/1a03898f-3d48-475e-ac98-272d57c7a41b)

# 5050 RGB SMD/SMT LED

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/afc6732a-e636-4cca-84c0-0ebc527579d8)

These surface-mount LEDs are an easy way to add a lot of colorful dots to your project. They're similar to the ones in our digital RGB LED strip, same size and shape. They are half a centimeter on a side, which makes them small but not so small that they are impossible to hand solder. There are three LEDs inside, red, green and blue and because they are so close together, they mix very nicely, without the need for a diffuser. The LED is also insanely bright, at a eyeball-blistering 3800mcd.    

Comes in a strip of 10 pieces.   
Please note this is a surface mount part! It is possible to solder thin wires to the pads but its designed for use on a SMT PCB.   

Red Vf: 2.8 to 3.1v (Typical 3.0v)  
Green Vf: 3.2 to 3.5V (Typical 3.4v)  
Blue Vf: 3.2 to 3.5V (Typical 3.4v)  
Red color: 625-630 nm   
Green color: 520-530 nm  
Blue color: 460-465 nm  
Red brightness @ ~20mA: 6000 mcd  
Blue brightness @ ~20mA: 7000 mcd  
Green brightness @ ~20mA: 9000 mcd   
Viewing Angle: 120-140 degree   

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/e653629f-aff5-4f39-8293-c6cbd1bc3f91)

# WS2812B Intelligent control LED 

## Features and Benefits
- Intelligent reverse connect protection, the power supply reverse connection does not damage the IC.   
- The control circuit and the LED share the only power source.   
- Control circuit and RGB chip are integrated in a package of 5050 components, form a complete control of pixel
point.    
- Built-in signal reshaping circuit, after wave reshaping to the next driver, ensure wave-form distortion not
accumulate.   
- Built-in electric reset circuit and power lost reset circuit.   
- Each pixel of the three primary color can achieve 256 brightness display, completed 16777216 color full color
display, and scan frequency not less than 400Hz/s.   
- Cascading port transmission signal by single line.   
- Any two point the distance more than 5m transmission signal without any increase circuit.   
- When the refresh rate is 30fps, cascade number are not less than1024 points.   
- Send data at speeds of 800Kbps.    
- The color of the light were highly consistent, cost-effective..  

## Applications
- Full-color module, Full color soft lights a lamp strip.   
- LED decorative lighting, Indoor/outdoor LED video irregular screen.   

## General description
WS2812B is a intelligent control LED light source that the control circuit and RGB chip are integrated in
a package of 5050 components. It internal include intelligent digital port data latch and signal reshaping ampli
fication drive circuit. Also include a precision internal oscillator and a 12V voltage programmable constant curr
e-nt control part, effectively ensuring the pixel point light color height consistent.    
The data transfer protocol use single NZR communication mode. After the pixel power-on reset, the DIN
port receive data from controller, the first pixel collect initial 24bit data then sent to the internal data latch,
the other data which reshaping by the internal signal reshaping amplification circuit sent to the next cascade
pixel through the DO port. After transmission for each pixel，the signal to reduce 24bit. pixel adopt auto resha
-ping transmit technology, making the pixel cascade number is not limited the signal transmission, only depend
on the speed of signal transmission.     
 LED with low driving voltage, environmental protection and energy saving, high brightness, scattering angl
e is large, good consistency, low power, long life and other advantages. The control chip integrated in LED
above becoming more simple circuit, small volume, convenient installation.     

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/e2137da4-5d11-4b55-ae76-aa2c525ec989)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/9cab18e7-6996-4999-b2d4-c0dcd0f84dc1)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/877d14e3-4aca-4064-bfb1-03222e2859df)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/4d5ba859-3331-4f96-9064-f719257e7116)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/63c1df96-d48f-4f41-ba1a-179336e8573a)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/acb38c12-1ad2-4ee7-ba5c-b23ed0bb6aba)
