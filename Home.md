## Overview

This project aims to explore the possibility of running the code of a kernel-provided service in different ways without compiling the service or the consumer: as sync syscall, as async syscall and as micro-kernel style userspace process.

To do this, a message passing interface is standardized, and a mechanism to link calling procedures into the calling process based on the state of the service code is implemented.

## Components

- For syscall ABI / Naming conventions / builtins, see [syscall](https://github.com/CircuitCoder/ChannelOS/wiki/syscall)
- For dynamic linking / VDSO mechanism, see [Dynamic Linking](https://github.com/CircuitCoder/ChannelOS/wiki/Dynamic-Linking).
  - Additionally, a separate crate facilitating VDSO / in-kernel dynamic linking has been decoupled from the rest of the project. See [CircuitCoer/kernel_prelink](https://github.com/CircuitCoder/kernel_prelink)
- For the wakeup mechanism, see [Wakeup](https://github.com/CircuitCoder/ChannelOS/wiki/wakeup)

## Example

An example, `putchar`, is included in this project. It's job is to print character into console. All three variants of service are implemented, currently with separate code:
- Sync syscall (0x100)
- Async syscall, in kernel process.
- Async syscall, userspace process.
  - The process is granted serial CAPatibility, which maps UART hardware into its memory space during launch. See line 63 in `src/service.rs`.

To run each variant, do the following:
- Sync syscall: select `putchar_sync` in src/process/mod.rs, which will link the sync calling procedure into caller process.
- Async in-kernel: select `putchar_async` in src/process/mod.rs, and put `putchar_kboot` in the `SERVICE_LIST` in src/service.rs
- Async userspace: select `putchar_async` in src/process/mod.rs, and put `putchar_uboot` in the `SERVICE_LIST` in src/service.rs