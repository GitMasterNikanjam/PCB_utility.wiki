Resistors are available in a large number of different package styles and sizes. The most commonly used today are the rectangular surface mount (SMD) resistors, but also the good old axial resistor is still used extensively in through-hole designs. This page provides information on the dimensions of SMD, axial, and MELF packages. It also provides some recommended land patterns for SMD components for solder attach to PCBs.   

# SMD Resistor Sizes

The shape and size of surface mount resistors are standardized, with most manufacturers using the JEDEC standards. The size of SMD resistors is indicated by a numerical code, such as 0603. This code contains the width and height of the package. So, the imperial code 0603 indicates a length of 0.060" and a width of 0.030".    

The SMD package code can be given in either imperial or metric units. In general, the imperial code is used more often to indicate the package size. Confusingly, even when the imperial naming convention is used, the metric dimensions are often used during the design of the printed circuit boards (PCBs). In general, you can assume the code is in imperial units, but the dimensions used are in mm. The SMD resistor size used depends primarily on the required power rating, the minimum feature size of the PCB manufacturing, and the limitations of the pick-and-place equipment. The following table lists the dimensions and specifications of commonly used surface mount packages.  

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/d84241de-4c4b-4962-b9f5-1496868c4779)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/4d548db1-e7c7-47d3-8ba6-5b2def1e8bf4)

# Solder Pad Land Pattern

When designing with surface mount components, the right solder pad size and land pattern should be used. The following table shows recommended dimensions of the land pattern for common surface mount packages. The table lists the dimensions for reflow soldering. For wave soldering, smaller pads are used.  

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/edbf7b03-c5b0-44da-97a3-76d5907da826)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/36a95d19-5afd-4fc7-b3fb-4449db9e12ae)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/465c82be-4d13-4282-94f7-2b41fd3e23cd)

# Axial Resistor Sizes

The size of axial resistors is not as standardized as the SMD resistors, and different manufacturers often use slightly different dimensions. Furthermore, the size of an axial resistor depends on the power rating and the type of resistor such as [carbon composition](https://eepower.com/resistor-guide/resistor-materials/carbon-composition-resistor/), [wirewound](https://eepower.com/resistor-guide/resistor-materials/wirewound-resistor/), [carbon film](https://eepower.com/resistor-guide/resistor-materials/carbon-film-resistor/), or [metal film](https://eepower.com/resistor-guide/resistor-materials/metal-film-resistor/). The following drawing and table give an indication of the dimensions of common carbon film and metal film axial resistors. Whenever the exact size needs to be known, always check the manufacturer datasheet of the component.  

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/e0d4d14e-8ae1-40f8-bc17-bc8aabd72779)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/fa3f9dc8-e5a6-46aa-9cd0-d795fd67851b)

# MELF Resistor Package Sizes

Metal electrode leadless face (MELF) is another type of surface mount resistor package.. The main advantage of using MELF instead of standard SMD packages is the lower thermal coefficient and better stability. The [temperature coefficient of resistance](https://eepower.com/resistor-guide/resistor-fundamentals/temperature-coefficient-of-resistance/) (TCR) of thin film MELF resistors is often between 25-50 ppm/K while standard thick film SMD resistors often have a TCR of > 200 ppm/K. The lower TCR of MELF resistors is due to their cylindrical construction. This cylindrical construction also gives the package distinct disadvantages, mainly when the components have to be placed using pick and place machines. Because of their round shape a special suction cup and more vacuum is required.

There are three common MELF package sizes: MicroMELF, MiniMELF and MELF. The following table lists the characteristics of these types.  

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/1034d8b9-139e-4ed3-b703-f5b7351019be)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/4534fdbf-ba41-47ea-9714-6cfee6d38fd5)

![image](https://github.com/GitMasterNikanjam/PCB_utility/assets/19185155/e02e1889-c8bd-45af-84cd-f29fc6cdfd90)
