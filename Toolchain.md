
## Appendex

#### GNU
According to Wikipedia,

> GNU is an extensive collection of free software that can be used as an operating system or can be used in parts with other operating systems. The use of the completed GNU tools led to the family of operating systems popularly known as Linux. Most of GNU is licensed under the GNU Project's own General Public License (GPL).

GNU is also **[open source](https://opensource.org/osd)**. In STEP, we try to use as many open source tools as we can.

#### gcc
GCC is the compiler developed by the [GNU Project](https://www.gnu.org/) and included in the GNU packages. It has the ability to compile C code into executable files that can be run on computer hardware. 

#### arm-none-eabi-gcc
 arm-none-eabi-gcc is a specific implementation of the GCC compiler that allows software developers to compile code for processors that use the ARM instruction set even if they are not programming on an ARM-based computer. This function is called *cross-compiling*. There are a bunch of different cross-compilers created by the GNU Project and they all follow the same naming convention (`architecture-vendor-(os-)abi`):
- `architecture`: The architecture of the hardware that will be running the binaries created by the compiler.
- `vendor`: The type of product. In our case, this value is `none` because our compiler is for a wide variety of ARM processors and applies to multiple devices from multiple companies.
- `os`: The operating system that will be executing the binary. In our case is this not specified because we will be running our application on bare metal with no operating system loaded on the hardware.
- `abi`: ABI stands for Application Binary Interface. In our case we are using the Embedded Application Binary Interface developed by the GNU Project. This is specifically design for embedded devices like microcontrollers. 
