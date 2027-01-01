# Lab 1 实验报告（第三章：多道程序与分时多任务）

## 一、实验实现简述

本章在 `ch3` 协作与抢占式多任务内核基础上实现了 `sys_trace` 系统调用（`SYSCALL_TRACE = 410`）以及按任务维度的系统调用次数统计：

1. **任务控制块与计数维护**（`os/src/task/task.rs`、`os/src/task/mod.rs`）
   - 在 `TaskControlBlock` 中新增 `syscall_times: BTreeMap<usize, usize>` 字段，用来记录每个任务各自调用过哪些系统调用及对应次数。
   - 在 `TASK_MANAGER` 初始化每个应用任务时将 `syscall_times` 初始化为空表，并在 `TaskManager` 中提供 `record_syscall` 和 `get_syscall_count` 两个方法（对外封装为 `record_current_syscall` 与 `get_current_syscall_count`）。

2. **系统调用分发与 `sys_trace` 实现**（`os/src/syscall/mod.rs`、`os/src/syscall/process.rs`）
   - 在 `syscall()` 入口处分发具体处理函数之前先调用 `record_current_syscall(syscall_id)`，保证当次系统调用（包括 `sys_trace` 本身以及可能触发任务切换的 `sys_yield`）都能准确记入当前任务。
   - 在 `sys_trace(trace_request, id, data)` 中按请求类型分三种情况处理：
     - `0`：直接按 `id` 作为字节地址执行 `read_volatile()`，返回读取到的字节值；
     - `1`：将 `data as u8` 通过 `write_volatile()` 写入 `id` 对应地址，返回 `0`；
     - `2`：查询当前任务调用号为 `id` 的累计次数并返回；
     - 其余非法 `trace_request` 返回 `-1`。

3. **调试踩坑记录**
   - 第一版把 `record_current_syscall(syscall_id)` 写在了 `match syscall_id` 之后，跑 `ch3_trace` 时在 `assert_eq!(2, count_syscall(SYSCALL_TRACE))` 处失败（返回了 `1`）。原因是 `sys_trace(2, SYSCALL_TRACE, 0)` 查询计数时，这次调用本身还没累加进去。把计数提前到分发前之后，`ch3_trace` 断言通过。

---

## 二、简答题

### 1. U 态权限限制说明

应用正确切换到 U 态后，执行 S 态特权指令（例如 `sret`）或直接访问 S 态 CSR（例如通过 `csrr` 读取 `sstatus`、`stvec`、`sscratch`）都会被硬件拦截并触发 `IllegalInstruction` 异常，陷入内核的 `trap_handler`；如果访问未授权地址或越界访存，也会触发相应的异常，内核会终止当前出错应用并调度下一个就绪任务继续运行，从而避免单个应用拖垮整个系统。

### 2. 结合 `os/src/trap/trap.S` 分析 `__alltraps` 与 `__restore`

1. **`__restore` 入口时的栈与使用场景**
   - 本章内核在 `trap_handler` 返回前已经把内核栈指针 `sp` 留在当前任务的 `TrapContext` 底部，同时 `TaskContext::goto_restore` 也会将新任务的 `ra` 设为 `__restore`、将内核栈顶指向构造好的初始 `TrapContext`。
   - 因此 `__restore` 有两种常见使用场景：一是普通 Trap（系统调用或时钟中断）处理结束后从内核态返回原用户任务；二是任务首次被调度时，经由 `__switch` 切入新任务的内核栈并跳转到 `__restore`，完成第一次进入 U 态。

2. **特殊处理的 CSR 寄存器（`sstatus`、`sepc`、`sscratch`）**
   - `__restore` 从内核栈的 `TrapContext` 中恢复了 `sstatus`（记录特权级 `SPP` 与中断使能状态，决定 `sret` 后回到 U 态）、`sepc`（记录返回用户态后继续执行的指令地址，系统调用返回前已在 `trap_handler` 中加 4 跳过 `ecall`）以及 `sscratch`（保存用户栈指针，供随后和 `sp` 交换）。

3. **为什么跳过 `x2`（`sp`）和 `x4`（`tp`）**
   - `x2`（`sp`）在保存/恢复过程中正用作当前内核栈指针来索引 `TrapContext`，不能在通用寄存器恢复循环里提前覆盖，因此放在最后通过 `sscratch` 交换恢复。
   - `x4`（`tp`）用于线程局部指针，本章单核教学内核和用户程序均未使用，因而跳过保存与恢复。

4. **`csrrw sp, sscratch, sp` 的作用**
   - 在 `__restore` 末尾释放完 `TrapContext`（`addi sp, sp, 34*8`）后，`sp` 指向内核栈顶，`sscratch` 保存着用户栈指针；执行 `csrrw sp, sscratch, sp` 后两者原子交换，变为 `sp` 指向用户栈、`sscratch` 保存内核栈顶，方便下一次 Trap 进入 `__alltraps` 时再换回来。
   - 同理，在 `__alltraps` 开头执行 `csrrw sp, sscratch, sp` 是为了立刻切到内核栈保存上下文，避免直接使用可能不可信的用户栈。

5. **`sret` 执行后的硬件行为**
   - CPU 将特权级切换为 `sstatus.SPP` 指定模式（U 态），将 `sstatus.SPIE` 恢复到 `SIE`，并把 `pc` 设置为 `sepc`，从此恢复用户态程序的执行。

---

## 三、实验总结与荣誉准则

- 本章通过实现 `sys_trace` 和任务级系统调用统计，梳理清楚了 `ecall` → `__alltraps` → `trap_handler` → `syscall` → `__restore` → `sret` 的完整链路，以及分时多任务下 `TaskManager` 管理各任务状态的方式。
- 本次实验代码与报告均独立完成，遵守课程荣誉准则。
