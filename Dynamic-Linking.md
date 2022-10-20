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

Codegen is done at compile time (Procedure macro)