# _**Universal Slave Boards USB Input/Output of Things**_

This proyect consists of a package of portable Firmware Libraries in C/C++, cross-compiled to several commercial microcontroller based boards (mentioned as "Slave" board). On the other hand an API library (static and dinamic) is also provided for Windows and Linux for de "Host" machine that runs a real world access application.

The aim is to provide to standard Host Machines (as PCs, Portable Devices, etc, with Windows or Linux OSs) several kinds of hardware I/O electrical interfaces to the real world (PWMs, Ins, Out, I2C, SPI, Serial, etc).

The link between the Host and de Slave board is the standard USB.
The access form the application (running in the Host) to the electrical I/Os provided for the Slave board is totally transparent, across a well defined and structured API.

Diferent brands and types of Slave boards and microcontrollers are totally transparent for the API and the application.
Each resource of same type is managed in the same way, of course considering the physical and functional limitations in each case (i.e. one board could provide SPI @1MHz and other boards could provide SPI @10MHz).

Of course the first question is how about the latency time from an order from the API (i.e. Out = On) and the actual electrical transition from 0V to 5V at the physical pin in the Slave board.





