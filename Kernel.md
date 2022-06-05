# [Kernel](https://github.com/0xffset/rOSt/blob/main/kernel)


## About this crate
Inside this crate is the entire implementation of the rOSt kernel. It is still in early development and rapidly changing and expanding. The feature list is subject to many changes and additions.

## Table of Contents
- Interrupts
- [Memory](Memory)
- Processes
- [Structures](Structures)

## [Debug](https://github.com/0xffset/rOSt/blob/main/kernel/src/debug.rs)
Defines a debuging log function that can be used to send debug messages via the serial port.

Also defined are functions for printing the systems memory map.

## [Init](https://github.com/0xffset/rOSt/blob/main/kernel/src/init.rs)
Houses the global vectors for storing registered and initialised drivers, as well as functions that allow to register and initialise said drivers.

This file defines one of the **most important** functions of the kernel. 

The `fn init(&'static BootInfo) -> KernelInformation` must be called as the first function after exiting the bootloader. It initialises and sets up:
- The memory
- The interrupts
- The syscalls 

## [Logger](https://github.com/0xffset/rOSt/blob/main/kernel/src/logger.rs)
Defines a logger trait that can be implemented by drivers and devices as a common logger interface.
