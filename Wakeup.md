## Overview

Each process has a pending bit in its PCB, indicating if it has pending unacknowledged wakeup.

The kernel has a global wakeup queue, which can be pushed in a lock-free manner.

When waking up another process, the call is deferred through the wakeup queue. This is to ensure minimum overhead for the calling process.

## Protocol

To ensure deadlock-free and relatively high performance, the sender, receiver and kernel should adhere to the following protocol:

Sender during send should do:
- First, check the buffer size. If not sufficient, wait on the completion queue.
- Write message.
- Check sleep flag，If clear (the correspondent is not sleeping), we're done. Otherwise, we need to do the following:
- syscall `wakeup`, using the queue address as a parameter. This request will be pushed into the internal queue, and handled later.

Kernel should perform deferred tasks during timer tick. If there is a deferred wakeup call, do:
- Lock scheduler.
- Regard of the target's state, set the pending bit in its PCB.
- If the target is not active, put it into the active scheduling state.
- Release scheduler lock.

Receiver during pop, if queue is empty, do:
- First, set `sleep` flag.
- Second, check again if queue is empty, if it's not, unset sleep and break.
- Syscall `sleep`

In kernel `sleep` syscall:
- Lock the scheduler.
- Atomatically unset and fetch the PCB pending bit. If it is set, immediately return.
- Remove from the ready scheduling state.
- Unlock the scheduler

## Code

The code for sync `wakeup` syscall fastpath is as followed:
```asm
trap_enter:
  beq a0, x0, wakeup_fast_path
  // ...
wakeup_fast_path:
  csrrw t0, sscratch, t0
  beq t0, x0, trap_cont

  STORE(t1, 0)
  STORE(t2, 1)
  csrr t1, scause
  bneq t1, U_CALL, trap_cont

  ld t1, WAKEUP_PAGE_BASE(t0)
  li t2, 1
  amoadd.d t2, t2, (t1)
  subi t2, t2, WORKQUEUE_CAP
  blt t2, x0, wakeup_full

  addi t2, t2, WORKQUEUE_CAP
  slli t2, t2, 3

  addi t2, t1, t2
  sd a1, (t2)

  LOAD(t1, 0)
  LOAD(t2, 1)
  csrrw t0, sscratch, t0
  sret
```