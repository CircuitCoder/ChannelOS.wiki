A decoupled standalone module can be found at [CircuitCoder/kernel_prelink](https://github.com/CircuitCoder/kernel_prelink), which is the preferred library to use as external dependency.

## Dynamic linker

ELF Parser: `object` crate.

During .text mapping, write GOT/PLT.

Currently: On x86, single **loaded** shared object in RWX. Next step:

- To support multiple shared object, we need a FS.
- Memory region attribute (RX for .text, RW for .data, etc.)
- Run on RISC-V

## Interface

Sync call: SysV-like ABI

Async call: Ring defined semantic

## vDSO

Codegen is done at compile time (Procedure macro).

All data / code is placed in `.data.vdso`, `.rodata.vdso` and `.text.vdso`. Upon loading, those segments are mapped into userspace (with ro / rx permissions)

Also, when mapping, kernel does partial fixup of GOT table. This enables us to use the ordinary `ld.so` in the userspace (or no linker at all).