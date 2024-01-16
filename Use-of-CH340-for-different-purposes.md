CH340 is a very common USB-to-serial interface IC for different purposes. With Arduino, ESP, or even adding a USB-serial port with any microcontroller this IC is a kind of legend now. So, let’s check it out!  

# What is CH340:   
CH340 is a USB bus conversion chip, it can realize USB to UART interface or USB to printer interface. In serial UART mode, CH340 provides a common MODEM liaison signal, used to expand the UART interface of the computer or upgrade the common serial device to a USB bus directly.    

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/c4a21c2e-5572-4bc6-b3fc-0ab1f15b8cea)

## CH340 with Arduino:   
For using with Arduino, you may find different circuits. But I’ve experienced faults with most of them. But there is one circuit, that you can follow blindfolded.    

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/c67d6959-f7b7-4352-9099-e60431d996df)

Many designs suggest using a resistor in series with the TxD and RxD pins between CH340 and Arduino. But those are really problematic. And I’ve faced many problems with those. But this circuit has no faults. Additionally, if you need to use LEDs, simply use them in the following configuration:   

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/2fe1de20-b7bd-4947-8f16-f14612662536)

Notes: When you are using with Arduino, make sure the VCC of CH340 & Arduino is the same, and in most cases it’s 5V.  

## CH340 with ESP32:  
When using with ESP32, it is little different because of ESP’s EN pin characteristics. In this case, the tested circuit is this:   

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/ddfd35fc-e69e-4407-85ce-95be103e60e6)

Here Q1 & Q2 can be transistors, but with transistors, I experienced failure in some cases. But using MOSFETs, it never failed. But, one very important thing to keep in mind. When you are using CH340 with ESP32, make sure that the VCC is 3.3V.  

## For USB to Serial conversion:
Simple, use this diagram without any tension.  

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/ddfd35fc-e69e-4407-85ce-95be103e60e6)

