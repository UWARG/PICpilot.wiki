The following schematic was last used at the time of the writing this document. The following schematic was last updated in 2011. You can check out the board schematics [here](https://drive.google.com/file/d/0BySpWXvmBM4JTTBIQmR0bXVOd1k/edit?usp=sharing). They may also be available within the Github repository. You will require [Diptrace](http://diptrace.com/download-diptrace/) in order to view the files. You can use the free version or use WARG's "Pro" license.

![Board Schematic](http://i.imgur.com/V1Oe8YG.png)

This board has 2 dspic33fj256710a chips. This is the PCB for the board. This is the labelled version:

![Board Schematic Labelled](http://i.imgur.com/nEdhiwz.png)

1. Microcontroller 1 - Attitude/Communication Manager

2. Microcontroller 2 - Path Manager

3. Input PWM

4. Output PWM

5. Output PWM Safety Relay

6. Output PWM Safety Relay Microcontroller

7. Output PWM Safety Relay Microcontroller Programming Port

8. Microcontroller 2 Programming Port

9. SPI2 Port - VectorNav-100

10. SPI2 Ports - GPS

11. Switching Power Supply 1

12. Switching Power Supply 2

13. Voltage Regulator

14. SPI2 Port - Used as a power source for the altimeter

15. UART1 Port - Debug

16. UART2 Port - Wireless Transmitter (Xbee)

17. SPI2 Port - Altimeter

18. UART1 Port - Debug

19. UART2 Port - Unused

20. Microcontroller 2 Programming Port

21. PWM input/output - Sonar

The important pins are listed below:

![Board Pinout](http://i.imgur.com/UFKNtO2.png)

The schematics for the board are below:

![Attitude Manager](http://i.imgur.com/TYwSp8G.png)
![Path Manager](http://i.imgur.com/MY3hXzZ.png)
![Ports](http://i.imgur.com/9sDYtfG.png)
![Other Power Stuff](http://i.imgur.com/J1iwVBz.png)

