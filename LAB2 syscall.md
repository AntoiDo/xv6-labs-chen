# LAB2 syscall

## trace的想法

这是一条完整的 **“用户态 → 内核态 → 返回用户态”** 的调用链。
 我把它拆成 7 个阶段，你可以对照源码逐步打断点、加打印看流程。

------

## 🧱 1. 用户态程序调用

文件：`user/trace.c`

```
int main(int argc, char *argv[]) {
  if (trace(atoi(argv[1])) < 0) {
    fprintf(2, "%s: trace failed\n", argv[0]);
    exit(1);
  }
  exec(argv[2], argv+2);
}
```

当你执行：

```
$ trace 32 grep hello README
```

流程是：

```
用户输入命令 → shell 解析 → 执行 user/trace 程序 → 调用 trace()
```

------

## 🚀 2. 用户态到内核态的跳转（系统调用入口）

文件：`user/usys.S`（由 `user/usys.pl` 自动生成）

```
trace:
    li a7, SYS_trace   # 把系统调用号放进寄存器 a7
    ecall              # 调用陷入指令，切换到内核态
    ret
```

关键点：

- 所有系统调用通过 `ecall` 指令进入内核态；
- `a7` 寄存器存 syscall 编号；
- 其他寄存器（a0~a5）存参数。

------

## ⚙️ 3. 内核接收陷入（trap 机制）

文件：`kernel/trap.c`

`usertrap()` 是所有从用户态陷入内核的入口函数。
 其中这段逻辑会识别系统调用：

```
if (which_dev == 2) {
  syscall();
  ...
}
```

意味着当 CPU 触发 `ecall` 指令时，内核会调用 `syscall()` 处理。

------

## 🧠 4. 调用 `syscall()` 分发函数

文件：`kernel/syscall.c`

`syscall()` 读取系统调用号并找到对应的实现：

```
void syscall(void) {
  int num = p->trapframe->a7;   // 取出 syscall 编号
  if (num > 0 && num < NELEM(syscalls) && syscalls[num]) {
    p->trapframe->a0 = syscalls[num]();  // 执行真正的 sys_* 函数
  } else {
    ...
  }
}
```

同时你会在这里添加打印逻辑，比如：

```
if (p->mask & (1 << num)) {
  printf("%d: syscall %s -> %d\n", p->pid, syscall_names[num], p->trapframe->a0);
}
```

------

## 🔩 5. 调用具体实现函数

文件：`kernel/sysproc.c`

这里有 `sys_trace()`：

```
uint64 sys_trace(void) {
  int mask;
  argint(0, &mask);       // 从用户态取参数（trace(atoi(argv[1]))）
  struct proc *p = myproc();
  p->mask = mask;         // 保存掩码
  return 0;
}
```

这一步完成了**内核中记录 trace 掩码**的任务。

------

## 🧬 6. 内核中定义逻辑函数

文件：`kernel/proc.c`

如果你写了一个独立函数：

```
int trace(int mask) {
  struct proc *p = myproc();
  p->mask = mask;
  return 0;
}
```

那就等价于 `sys_trace()` 调用了它。
 不过一般来说，直接在 `sys_trace()` 里改 `p->mask` 就够了。

------

## 🧯 7. fork 继承 trace 掩码

文件：`kernel/proc.c`

当进程调用 `fork()` 时，复制父进程的 trace 状态：

```
np->mask = p->mask;
```

这样子进程也会继承 trace 设置，保证后续系统调用继续被追踪。

------

## 🧾 8. 输出 trace 日志（返回前打印）

还是 `syscall.c` 里，`syscall()` 执行完一个系统调用后打印信息：

```
if (p->mask & (1 << num)) {
  printf("%d: syscall %s -> %d\n", p->pid, syscall_names[num], p->trapframe->a0);
}
```

这里的 `syscall_names[]` 是你在同文件定义的字符串数组：

```
static char *syscall_names[] = {
  [SYS_fork] "fork",
  [SYS_exit] "exit",
  [SYS_wait] "wait",
  ...
  [SYS_trace] "trace",
};
```

------

# 🧭 调试建议

| 调试点         | 可加打印内容       | 目的                     |
| -------------- | ------------------ | ------------------------ |
| `sys_trace()`  | 打印 mask 值、pid  | 确认用户参数传入是否正确 |
| `fork()`       | 打印新老 pid、mask | 检查继承是否生效         |
| `syscall()` 前 | 打印 num、p->mask  | 看看哪些系统调用被追踪   |
| `syscall()` 后 | 打印返回值         | 对比输出格式与题目要求   |

------

# 🔁 总体流程图

```
user/trace → user/usys.S (ecall)
   ↓
kernel/trap.c:usertrap()
   ↓
kernel/syscall.c:syscall()
   ↓
kernel/sysproc.c:sys_trace()
   ↓
kernel/proc.c:fork()继承mask
   ↓
kernel/syscall.c:syscall()打印日志
   ↓
返回用户态
```

------

当你理解这条链路后，调试起来就很顺了：

- 如果 trace() 参数没生效 → 看 `sys_trace()`。
- 如果子进程不打印 → 看 `fork()`。
- 如果系统调用不输出 → 看 `syscall()` 打印逻辑。