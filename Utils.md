# [Utils](https://github.com/0xffset/rOSt/blob/main/utils)

## About this crate
This crate houses a multitude of different utility functions/structs. These utilities are independent of the specific kernel implementation and purely help to aid in the development of the kernel.

## Table of Contents
- [Array combiner](#array-combiner)
- [Byte reader](#byte-reader)
- Constants (skipped)
- [Port extensions](#port-extensions)
- [Static stack](#static-stack)

## [Array combiner](https://github.com/0xffset/rOSt/blob/main/utils/src/array_combiner.rs)

This struct is used to combine multiple arrays (of different sizes) into one static array.

## [Byte reader](https://github.com/0xffset/rOSt/blob/main/utils/src/byte_reader.rs)

This struct allows for reading a slice in chunks.

It stores the slice and the current position in the slice and is accessed by the `read_X` methods (where `X` is the size of the chunk to read). 

Simultaneously, it also provides the `read_enum_X` method (where `X` is the size of the chunk to read) which reads a chunk from the slice and converts it to an enum value. 

Using the `read_slice` method you can read a slice of a specific size (specified by a [constant generic](https://blog.rust-lang.org/2021/02/26/const-generics-mvp-beta.html)) from the reader.

## [Port extensions](https://github.com/0xffset/rOSt/blob/main/utils/src/port_extensions.rs)

These traits simply provide extensions for the [PortGeneric<T, A>](https://docs.rs/x86_64/0.14.9/x86_64/instructions/port/struct.PortGeneric.html).

## [Static stack](https://github.com/0xffset/rOSt/blob/main/utils/src/static_stack.rs)
This is a simple stack implementation of static size (using [constant generics](https://blog.rust-lang.org/2021/02/26/const-generics-mvp-beta.html)), that is meant to be used for the kernel's stack.
