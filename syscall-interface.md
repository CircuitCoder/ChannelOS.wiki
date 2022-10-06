Syscalls are mainly transmitted through

## Synchronous syscall

These syscalls are called using `ecall`. `a0` should be the `func`, and subsequent arguments given in `a1..4` (if any). Return values are returned in `a0`.

- `void wfe()`: Sleep and wait for any wake-up event. If there is a pending wakeup call, this thread is immediately woken up.
- `void wakeup(uint64_t queue)`: Wake up the corresponding thread responsible for handling requests in the queue at address `queue`.

## Asynchronous syscall
All other syscalls are routed through async rings. A single-direction queue occupies one page and has the following memory layout:

```cpp

// arg_count + 1 should be power of 2
template<int arg_count>
struct Queue {
  uint8_t remote_sleeping; // Is the receiving end sleeping?
  uint8_t received; // Received counter
  uint8_t transmitted; // Transmitted counter
  uint8_t closed; // The other end has closed it.
  uint8_t _paddings[4];
  
  // Natural padding
  struct {
    uint64_t ident; // Lower 63 bits are request identifiers. The highest bit indicates that it's a request (=0) or response (=1).
    uint64_t args[arg_count];
  } events[];
}

// Rings are always in read-only memory for both parties.
struct Ring {
  Queue *outgoing;
  Queue *incoming;
}
```

`arg_count` should be at least 1. This is to guarantee that counters won't overflow. For completion queues, that one argument can be a return value separated from the error code. Each queue operates like a ring buffer. It's guaranteed that for paired rings, each request must have a response (so that when send queue is saturated, the process can simply call `wfe()`).

Process / kernel threads can provide "services", and connect to other services using rings (2 queues). the `BASE` service is provided by the kernel. During startup, userspace processes have the following argument passed to its registers:

- a0: `BASE` service: ring.

The list of services provided by the kernel and other core processes are given below.

- `BASE (0x0, cannot be requested)`
- `KERN_FS (0x FF 4B 45 52 4E 5F 46 53)`

All ring types:

### BASE ring

To-kernel queue arg\_count = 3. Method identifier are sent in `arg[0]`.

- `[0x0] listen: (service: uint64_t) -> Ring *`: Listen on a certain service. Returns an anonymous `SERVICE` ring for incoming connections.
- `[0x1] connect: (service: uint64_t, init: uint64_t) -> Ring *`: Create a ring to the service given by the identifier.
- `[0x2] alloc_page: () -> void *`: Allocate page.
- `[0x3] share_page: (pid: uint64_t, page: void *) -> uint64_t`: Get a one-time-use token for sharing a page owned by this process to another process.
- `[0x4] recv_page: (token: uint64_t) -> void *`: Receive a shared page.
- `[0x5] create_ring: (pid: uint64_t) -> (Ring *, uint64_t)`: Create an anonymous ring, and a token to share to another process.
- `[0x6] recv_ring: (token: uint64_t) -> Ring *`: Connect to an anonymous ring.
- `[0x7] close_ring: (ring: Ring *) -> ()`: Close ring, dropping any unprocessed data.

From-kernel queue arg\_count = 0.

### SERVICE ring

From-kernel queue arg\_count = 3. The remote pid is sent in `arg[0]`, address of ring at `arg[1]`. To-kernel queue arg\_count = 1, reserved. Process must send 0 in `arg[0]`.