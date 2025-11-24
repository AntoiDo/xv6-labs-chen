# 🧠 xv6 页表与 pgaccess 实验完全复盘解惑指南

用于你以后复习与回顾

## 目录

虚拟内存与页表：你真正需要知道的三件事

三级页表结构：为什么三级 ≠ 三页

页表页 vs 数据页：你之前最容易混淆的问题

walk() 是怎么从 VA 找到 PTE 的

mappages / uvmcreate / kalloc 之间的关系

proc_pagetable：你写的 USYSCALL 代码为什么不对

Part 2 页表打印：格式含义与“当前是第几层”的判断

Part 3 pgaccess 实验：你最关键的理解障碍

pgaccess 的完整实现思路

总结：这一切最终是怎样串起来的

## 虚拟内存与页表：你真正需要知道的三件事

你在整个实验中多次卡住，是因为没有把以下三件事区分开：

“页表结构”是三级，但可以有很多“页表页”

页表页与用户数据页是完全不同的东西

Sv39 虚拟地址分 3 个 index，正好对应三级页表

页表是一个“树状结构”，三级意味着树高为 3，而不是节点数量仅为 3。

## 三级页表结构：为什么三级 ≠ 三页

Sv39 结构：

VA:
39..63  unused
30..38  L2 index
21..29  L1 index
12..20  L0 index
0..11   offset


解析 VA 要经过：

L2 页表页 → L1 页表页 → L0 页表页 → 物理页


但 每一级都可以有 512 个 entry，所以：

你 malloc 32 页 → 会产生至少 1～2 个 L0 页表页
如果跨越范围更大，L1、L2 页都可能增加

三级是 高度，不是 大小。

## 页表页 vs 数据页：你之前最容易混淆的问题

你问过：

“我们系统不是三级页表吗，那不就只有三页？为什么有 npage？为什么有 32 页？”

这是因为你把两种“页”混在了一起：

1. 页表页（page table page）

用来存 PTE

大小为 4KB

每个页含 512 个 PTE

walk/mappages/uvmcreate/kalloc 会创建它们

属于“内核管理的结构”

2. 用户数据页

malloc / sbrk 分配出来的

代码段、数据段、栈等

你真正读写的 buf、数组、变量都在这里

属于“用户空间”

你 malloc(32*4096) → 得到 32 页 数据页
不是页表页！

## walk() 是怎么从 VA 找到 PTE 的

这是你最困惑的函数。

核心思路：

按 3 个 index 逐层下降，遇到页表页不存在就 kalloc 新的页表页。

伪代码解读：

pagetable = root(页表根)
for level = 2 → 1:
    index = PX(level, va)  // 从 VA 提取对应的9位index
    pte = pagetable[index]

    if pte 有效：
        pagetable = PTE2PA(pte)  // 指向下一层页表页
    else：
        如果 alloc=0 → 返回失败
        否则 alloc=1 → kalloc 一个新的页表页
            memset 为 0
            用新的物理地址更新 pte，并设置有效位
最终返回 L0 页表的 pte 地址


一句话总结：

walk 是虚拟内存世界的“目录查找器”——逐层打开目录页，直到找到目标条目。

## mappages / uvmcreate / kalloc 之间的关系

你问过：

“uvmcreate 和 kalloc 是什么关系？”
“一个进程能有多个页表吗？”

核心关系如下：

1. uvmcreate()

创建页表根（1页）

内容全 0

只创建 L2 根，不包含任何映射

2. mappages()

通过 walk() 找到 L0 位置

写入 PA、权限位等

必要时创建 L1/L0 页表页

3. kalloc()

分配物理页（可能是数据页、页表页、trapframe、内核栈等）

一个进程只有一个页表根，但它可以有很多“页表页”。

## proc_pagetable：你写的 USYSCALL 代码为什么不对

你之前写的：

mappages(pagetable, USYSCALL, PGSIZE, (uint64)getpid(), PTE_R | PTE_U)


你认为：

“让 USYSCALL 这个虚拟地址指向 getpid() 的地址，这样用户读这个地址就相当于取 pid。”

但 getpid 是函数，函数地址不是 pid，而且这个地址是内核地址，用户态不能访问。

正确做法是：

映射一页用户可读但不可写的页
里面存放 pid、ticks、或其他只读信息

例如：

uint64 page = kalloc();  
*(int*)page = myproc()->pid;  

mappages(pagetable, USYSCALL, PGSIZE, page, PTE_U | PTE_R);

## Part 2 页表打印：格式含义与当前是第几层的判断

打印格式大概是：

pagetable 0x0000000087f6e000
 ..0: pte ...
 .. ..0: pte ...
 .. .. ..0: pte ...


每一层递归会增加两个空格，你几次问：

“如何判断当前是第几层？”

你递归时传入 level 即可：

vmprint(pagetable, 2); // 从 L2 开始打印


之后：

vmprint(child, level-1)


level=2 → L2
level=1 → L1
level=0 → L0

你不需要根据空格推断，只要递归参数传对就行。

## Part 3 pgaccess 实验：你最关键的理解障碍

你问：

1. “buf[PGSIZE*n] 不就访问每页第一个字节吗？”

是的，就是为了触发这个页的 A（accessed）位。

只要访问一个字节，硬件就会设置：

PTE_A = 1


它不需要访问整页。

2. “那些标志位在哪里查？”

答案在 riscv.h：

#define PTE_V 0x001
#define PTE_R 0x002
#define PTE_W 0x004
#define PTE_X 0x008
#define PTE_U 0x010
#define PTE_G 0x020
#define PTE_A 0x040   // accessed
#define PTE_D 0x080


你需要读 PTE_A，并清空它。

3. “pgaccess 要做什么？”

pgaccess 做三件事：

从 VA 开始的连续 npages 页，找到每一页的 PTE

读 PTE_A 位收集信息

把 PTE_A 清零

然后把结果放到 abits 里返回给用户。

## pgaccess 的完整实现思路

系统调用处理：

sys_pgaccess():
    copyin user args: base, npages, abits
    for (i=0; i<npages; i++):
        va = base + i*PGSIZE
        pte = walk(p->pagetable, va, 0)
        if (PTE_A set):
            abits |= (1<<i)
            清除该 PTE 的 PTE_A
    copyout abits 给用户


用户测试代码：

buf = malloc(32*PGSIZE);
pgaccess(buf,32,&abits);
buf[1*PGSIZE]+=1; // 访问第1页
buf[2*PGSIZE]+=1; // 访问第2页
buf[30*PGSIZE]+=1;// 访问第30页
pgaccess(buf,32,&abits);


最后 abits 应是：

1<<1 | 1<<2 | 1<<30

## 总结：这一切最终是怎样串起来的
如果你把这三点牢牢记住，一切都会变得简单：

三级页表 ≠ 3 页，而是树的高度为 3

页表页（存 PTE）与用户数据页（存程序数据）完全不同

walk/mappages 是创建与查找页表结构的核心，pgaccess 是检查页访问位

理解了这三点，xv6 页表的所有实验（vmprint、USYSCALL、pgaccess）都会变得清晰明了。