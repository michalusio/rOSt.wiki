# Kernel - Memory

## DESCRIPTION
This folder houses the majority of memory management code used by the kernel.

## Table of Contents
- [Allocator](#allocator)
- [Frame allocator](#frame-allocator)
- [Heap](#heap)
- [Memory init](#memory-init)
- [Page table](#page-table)

Contains functions to save the initial CR3 register value and to switch from user to kernel memory (`fn with_kernel_memory<T, V>(action: T) -> V where T: Fn() -> V`, `fn switch_to_kernel_memory()`).

## [Allocator](https://github.com/0xffset/rOSt/blob/main/kernel/src/memory/allocator.rs)
Sets rusts allocator to use the rOSt allocator.

## [Frame allocator](https://github.com/0xffset/rOSt/blob/main/kernel/src/memory/frame_allocator.rs)
Contains the `struct FullFrameAllocator` which holds the memory map and returns usable frames. 

## [Heap](https://github.com/0xffset/rOSt/blob/main/kernel/src/memory/heap.rs)
Defines constants for the kernel's heap start address and size as well as a function that initialises the kernel's heap memory by allocating hardware frames for the kernel's heap pages.

## [Memory init](https://github.com/0xffset/rOSt/blob/main/kernel/src/memory/memory_init.rs)

## [Page table](https://github.com/0xffset/rOSt/blob/main/kernel/src/memory/page_table.rs)
Contains the global memory mapper.

Defines functions to initialise the memory mapper and a function to map a page to a frame.
