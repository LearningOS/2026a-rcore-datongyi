# Lab 3 实验报告（第五章：进程管理）

## 一、实验实现简述

本章在 `ch5` 进程管理框架上补齐了第四章遗留的虚存相关系统调用，并实现了 `sys_spawn`、`sys_set_priority` 与 Stride 调度算法：

1. **虚存与时间相关系统调用**（`os/src/mm/memory_set.rs`、`os/src/syscall/process.rs`）
   - `sys_get_time`：调用 `get_time_us()` 构造 `TimeVal`，通过 `translated_byte_buffer` 按页分段拷贝到用户态缓冲区，避免 `TimeVal` 跨两页时写越界。
   - `sys_mmap`：检查 `port` 是否合法（仅低 3 位有效且非 0）、`start` 是否按页对齐以及加法是否溢出；随后扫描 `[start_vpn, end_vpn)` 确认无已映射页，再调用 `insert_framed_area` 建立用户页映射。
   - `sys_munmap`：检查对齐与整个待释放区间是否均已有效映射；随后遍历已有 `MapArea`，对重叠部分调用 `unmap_one` 解除页表映射并回收对应物理页帧，同时保留原 `MapArea` 左右两侧未解除映射的子区间。

2. **直接创建子进程 `sys_spawn`**（`os/src/task/task.rs`、`os/src/syscall/process.rs`）
   - 新增 `TaskControlBlock::spawn`，直接用 `MemorySet::from_elf(elf_data)` 为子进程构建全新的地址空间与用户栈，分配新的 PID 和内核栈，初始化指向 `entry_point` 的 `TrapContext`，设置 `parent` 为当前进程弱引用并把子进程加入父进程的 `children` 列表，最后在 `sys_spawn` 中调用 `add_task` 并返回子进程 PID。
   - 相比 `fork + exec`，`spawn` 省去了复制父进程地址空间再立刻丢弃的开销。

3. **Stride 调度与优先级设置**（`os/src/task/task.rs`、`os/src/task/manager.rs`、`os/src/syscall/process.rs`）
   - 在 `TaskControlBlockInner` 中增加 `priority: usize`（默认初始值 `16`）与 `stride: usize`。
   - `sys_set_priority(prio)` 校验 `prio >= 2`，合法时更新当前任务优先级并返回 `prio`，否则返回 `-1`。
   - `TaskManager::fetch` 取 `BIG_STRIDE = isize::MAX as usize`，遍历就绪队列按有符号差值 `(a.wrapping_sub(b) as isize) < 0` 选出 `stride` 最小的任务，移除后按 `pass = BIG_STRIDE / priority` 累加 `stride = stride.wrapping_add(pass)`。
   - 在 `fork` 和 `spawn` 中令子进程继承父进程当前的 `stride`，使新创建进程与现有进程的 `stride` 差值始终保持在合法范围内。

4. **调试踩坑记录**
   - 第一版在 `sys_set_priority` 里把下界错写成了 `prio < 1`，导致 `ch5_setprio` 测 `set_priority(1)` 时返回了 `1` 而不是 `-1`，触发断言失败。改为 `prio < 2` 后通过。
   - 第一版在 `TaskManager::fetch` 中直接用无符号 `<` 比较 `stride` 且子进程初始 `stride` 设为 `0`。因为 `BIG_STRIDE = isize::MAX`，默认优先级 `16` 下调度约 32 次 `stride` 就会发生 64 位无符号回绕；一旦某个任务回绕到较小值，无符号比较会一直选中该任务，其他任务（如 `ch3_sleep`、`ch3_sleep1`）彻底饥饿直至 QEMU 超时退出。改成有符号差值比较 `stride_lt` 并让 `fork`/`spawn` 继承父进程 `stride` 后，所有测例包括 `ch5_stride` 均正常运行结束。

---

## 二、简答题

### 1. `fork + exec` 与 `spawn` 的区别

- `fork` 会把父进程的整个用户地址空间复制一份给子进程，紧接着 `exec` 又会把刚复制出来的页表和物理页帧全部回收，重新解析 ELF 建新地址空间，中间存在大量无用拷贝。
- `spawn` 一步到位直接根据目标 ELF 建立子进程地址空间并挂到父进程下，省去了地址空间拷贝和回收的开销；缺点是不像 `fork` 和 `exec` 分离那样方便在两者之间由用户态灵活调整子进程环境（如重定向文件描述符等）。

### 2. Stride 调度溢出与有符号差值比较

- 设无符号 `stride` 位宽为 $W$（此处为 64 位），只要任意时刻就绪队列中最大与最小 `stride` 之差满足：
  $$\text{STRIDE\_MAX} - \text{STRIDE\_MIN} \le \text{PASS\_MAX} \le \frac{2^W - 1}{2}$$
  那么即使 `stride` 累加发生无符号回绕，两个任务真实的先后顺序仍可通过有符号差值 `(a.wrapping_sub(b) as isize) < 0` 准确还原。
- 本实现取 `BIG_STRIDE = isize::MAX as usize`（$2^{63}-1$），由于最低合法优先级为 $2$，最大步长 $\text{PASS\_MAX} = \lfloor \text{BIG\_STRIDE}/2 \rfloor = 2^{62}-1 < 2^{63}-1$；同时 `fork`/`spawn` 继承父进程的 `stride`，保证新进程不会因 `stride = 0` 与正在运行进程拉开超过半个值域的差距，因此上述不等式始终成立，且最高优先级 `isize::MAX` 下 `pass = 1` 也不会退化为 0。

---

## 三、实验总结与荣誉准则

- 本章完成了 `sys_get_time`、`sys_mmap`/`sys_munmap`、`sys_spawn` 和 Stride 优先级调度，尤其通过一次真实超时排查加深了对无符号回绕比较和进程创建初始 `stride` 设定的理解。
- 本次实验代码与报告均独立完成，遵守课程荣誉准则。
