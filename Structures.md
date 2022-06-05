# Kernel - Structures

## DESCRIPTION
This folder contains structures that are used by the kernel.

## Table of Contents
- [Driver](#driver)
- [Kernel Information](#kernel-information)

## [Driver](https://github.com/0xffset/rOSt/blob/main/kernel/src/structures/driver.rs)
This structure is used to represent a driver. 

Currently a driver is only compossed of an 128-Bit id. 

Additionally a function type for future use to enable drivers to be loaded from disk is defined here.

## [Kernel Information](https://github.com/0xffset/rOSt/blob/main/kernel/src/structures/kernel_information.rs)
This file defines a number of important structures containing kernel information that was passed by the bootloader.

-  `struct KernelInformation`
    Holds information about the bootloader and the memory.

-  `struct KernelFrameBuffer`

    Holds information about the frame buffer supplied by the bootloader.
