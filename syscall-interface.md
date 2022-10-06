Syscalls are mainly transmitted through

## Synchronous syscall

These syscalls are called using `ecall`. `a0` should be the `func`, and subsequent arguments given in `a1..4` (if any). Return values are returned in `a0`.

- `void wfe()`: Sleep and wait for any wake-up event. If there is a pending wakeup call, this thread is immediately woken up.
- `void wakeup(uint64_t queue)`: Wake up the corresponding thread responsible for handling requests in the ring at address `queue`.

## Asynchronous syscall
All other syscalls are routed through async rings. A single-direction queue occupies one page and has the following memory layout:

```cpp

// arg_count + 1 should be power of 2
template<int arg_count>
struct Queue {
  uint8_t remote_sleeping; // Is the receiving end sleeping?
  uint8_t received; // Received counter
  uint8_t transmitted; // Transmitted counter
  uint8_t _padding;
  Queue<?> *companion; // Address of companion queue. If this is a single-direction queue, this is set to nullptr.
  
  // Natural padding
  struct {
    uint64_t method_or_err;
    uint64_t args[arg_count];
  } events[];
}
```

`arg_count` should be at least 1. This is to guarantee that counters won't overflow. For completion queues, that one argument can be return value separated from error code.

Process / kernel threads can provide "services", and connect to other services using rings (2 queue). the `BASE` service is provided by the kernel. During startup, userspace processes have the following argument passed to its registers:

- a0: `BASE` service: send queue.
- a1: `BASE` service: completion queue.

The list of services provided by the kernel and other core processes are given below.

### BASE service (0x0, cannot be requested)

Send queue arg\_count = 3, completion queue arg\_count = 1.

- `[0x0] queue\_to: (service: uint64_t) -> uint64_t`: Create a queue to the service given by the identifier.
- `[0x1] alloc_page: () -> uint64_t`: Allocate page.
- `[0x2] share_page: (page: uint64_t) -> uint64_t`: Get a one-time-use token for sharing a page owned by this process to another process.
- `[0x3] recv_page: (remote_page: uint64_t, token: uint64_t) -> uint64_t`: Receive a shared page. `remote_page` is the page address in the sharer's address space.