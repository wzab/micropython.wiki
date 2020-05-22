# Blackpill with STM32F411 and SD card
After programming the MicroPython to the Blackpill board based on STM32F411CEU6, there is only ca. 40 kB space left for Python scripts. Fortunately it is possible to add an SD card connected in 1-bit mode.
See the ["blackpill"](https://github.com/wzab/micropython/tree/blackpill) branch in my repository, that uses the Blackpill board definitions obtained from https://github.com/YXZhu/micropython repository.
I have modified the board description, creating the [WeAct_F411CE_SD](https://github.com/wzab/micropython/tree/blackpill/ports/stm32/boards/WeAct_F411CE_SD) board definition.
Below is a picture of the working system. As you can see, the SD card is connected to the breadboard.
![Blackpill with SD](images/Blackpill411_SD.jpg)
If you need a higher speed, you may enable 4-bit data bus (and sacrifice three more pins for SD communication).

In the 1-bit mode the necessary connections are:
* A6 - CMD - DI (MOSI)
* B15 - CM - CLK
* B7 - D0 - DO (MISO)

An example of routing wires in the breadboard with SD-card socket is shown in the pictures below (without and with the SD-card socket, as wires are routed below the socket).

![Breadboard for Blackpill with SD socket (socket not mounted)](images/not_mounted.jpg)

![Breadboard for Blackpill with SD socket (socket mounted)](images/mounted.jpg)

