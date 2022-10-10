Sender:
- 检查缓冲区大小
- 写入新消息
- 检查 sleep flag，如果 clear，不用继续
- syscall 唤醒目标
- 唤醒直接写入一个 queue，立即返回。等待固定时间片唤醒后一起 flush

Kernel deferred:
（Scheduler 加锁）
- 无论目标是否 awake，标记 pending
- 如果目标不活跃，放入 Scheduling 队列
（Scheduler 释放）

Receiver:
- 如果队列空，首先 set sleep flag
- 再次检查队列，如果空，syscall sleep
（scheduler 加锁）
- 内核中如果看到有 pending wakeup，直接返回
- 设置为 sleeping
（scheduler 释放）