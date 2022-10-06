Syscalls are mainly transmitted through

## Synchronous syscall

These syscalls are called using `ecall`. `a0` should be the `func`, and subsequent arguments given in `a1..4` (if any). Return values are returned in `a0`.

- `void wfe()`: Sleep and wait for any wake-up event. If there is a pending wakeup call, this thread is immediately woken up.
- `void wakeup(uint64_t queue)`: Wake up the corresponding thread responsible for handling requests in the queue at address `queue`.

## Asynchronous syscall
All other syscalls are routed through async rings. A single-direction queue occupies one page and has the following memory layout:

```cpp

// arg_count + 2 should be power of 2
template<int arg_count>
struct Queue {
  uint8_t remote_sleeping; // Is the receiving end sleeping?
  uint8_t received; // Received counter
  uint8_t transmitted; // Transmitted counter
  uint8_t _padding;
  Queue<?> *companion; // Address of companion queue. If this is a single-direction queue, this is set to nullptr.
  
  // Natural padding
  struct {
    uint64_t ident; // Lower 63 bits are request identifiers. The highest bit indicates that it's a request (=0) or response (=1).
    uint64_t method_or_err;
    uint64_t args[arg_count];
  } events[];
}
```

`arg_count` should be at least 1. This is to guarantee that counters won't overflow. For completion queues, that one argument can be a return value separated from the error code. Each queue operates like a ring buffer. It's guaranteed that for paired rings, each request must have a response (so that when send queue is saturated, the process can simply call `wfe()`).

Process / kernel threads can provide "services", and connect to other services using rings (2 queues). the `BASE` service is provided by the kernel. During startup, userspace processes have the following argument passed to its registers:

- a0: `BASE` service: To-kernel queue.

The list of services provided by the kernel and other core processes are given below. All queue passed in return values are given in the direction of the outgoing queue.

### BASE service (0x0, cannot be requested)

To-kernel queue arg\_count = 2.

- `[0x0] queue_to: (service: uint64_t) -> uint64_t`: Create a queue to the service given by the identifier.
- `[0x1] alloc_page: () -> uint64_t`: Allocate page.
- `[0x2] share_page: (page: uint64_t) -> uint64_t`: Get a one-time-use token for sharing a page owned by this process to another process.
- `[0x3] recv_page: (token: uint64_t) -> uint64_t`: Receive a shared page.
- `[0x4] create_ring: () -> (uint64_t, uint64_t)`: Create an anonymous ring, and a token to share to another process.
- `[0x5] recv_ring: (token: uint64_t) -> uint64_t`: Connect to an anonymous ring.

From-kernel queue arg\_count = 2

- `[0x0] accept: (service: uint64_t, queue: uint64_t) -> ()`: Accept incoming connection to service.