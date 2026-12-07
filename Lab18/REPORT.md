# Operating Systems: Laboratory Work No. 18

**Build a User-Level Thread Switch** (Track B: Build Your Own Small OS, xv6)

**Elaborated by:** Veacheslav Morari, FAF-243
**Verified by:** Patricia Reţman

---

## Contents

- [Introduction](#introduction)
- [1. The switch](#1-the-switch)
- [2. Run it](#2-run-it)
- [Conclusion](#conclusion)

---

## Introduction

In Lab 13 the kernel put processes to sleep and woke them up, but the real moment of changing from one flow of execution to another stayed hidden inside `sleep` and `sched`. The purpose of this laboratory work is to build that moment myself, in user space, with no change to the kernel. I write a tiny thread library for xv6: threads are created, each one gets its own stack and its own saved registers, and a short assembly function, `thread_switch`, swaps one set of registers for another, exactly like the kernel `swtch`. The new files are `user/uthread.c` and `user/uthread_switch.S`; the two Makefile edits are in `Makefile.patch`; the answer to the Observe question is in `notes.txt`.

## 1. The switch

**1.1 The saved context.** A thread that is switched out must be able to continue later as if nothing happened. The registers that a C function has to preserve across a call are the *callee-saved* ones, and these are all that the switch has to keep: the return address `ra`, the stack pointer `sp`, and `s0` to `s11`. That is 14 registers of 8 bytes each, so `struct context` has 14 fields of type `uint64`, in this order:

```c
struct context {
  uint64 ra;
  uint64 sp;
  uint64 s0;
  uint64 s1;
  /* ... s2 .. s10 ... */
  uint64 s11;
};
```

Each `struct thread` holds one `context`, an 8192-byte stack aligned to 16 bytes, and a `state` that is `FREE`, `RUNNING` or `RUNNABLE`. The table `all_thread[4]` has room for main and three threads.

**1.2 The assembly: user/uthread_switch.S.** `thread_switch(old, new)` receives two pointers in the argument registers `a0` and `a1`. It stores the 14 registers into the structure at `a0` (offsets 0, 8, ..., 104), loads the same 14 from the structure at `a1`, and returns:

```
thread_switch:
	sd ra, 0(a0)
	sd sp, 8(a0)
	sd s0, 16(a0)
	...
	sd s11, 104(a0)

	ld ra, 0(a1)
	ld sp, 8(a1)
	ld s0, 16(a1)
	...
	ld s11, 104(a1)

	ret
```

**1.3 Starting a new thread: thread_create.** A thread that has never run has nothing to restore, so `thread_create` prepares its context by hand. Two lines are enough:

```c
t->ctx.ra = (uint64)func;                    /* first switch "returns" into func */
t->ctx.sp = (uint64)t->stack + STACK_SIZE;   /* top of the thread's own stack */
```

The stack grows downwards, so the stack pointer starts at the highest address of the thread's stack array. When the scheduler switches to this thread for the first time, the final `ret` of `thread_switch` jumps to `ra`, which is the first instruction of `func`, and `func` runs on its own stack.

**1.4 Switching: thread_schedule.** The scheduler finds the next `RUNNABLE` thread in round-robin order, starting after the current one. If it is a different thread, three things are done before the switch: the old thread is remembered in a local variable, the next thread is marked `RUNNING`, and `current_thread` is moved to it. The order matters, because after `thread_switch` the code runs in the other thread and the old pointer would be lost:

```c
struct thread *old = current_thread;
next_thread->state = RUNNING;
current_thread = next_thread;
thread_switch(&old->ctx, &next_thread->ctx);
```

**1.5 Makefile.** `_uthread` was added to `UPROGS`, and a rule at the end of the file links `uthread.o` together with `uthread_switch.o` (the generic rule for programs knows only one object file). The rule is in `Makefile.patch`. The build needed no change in the kernel.

## 2. Run it

`thread_a`, `thread_b` and `thread_c` are three copies of the same function. Each prints that it started, waits until the other two have started (yielding while it waits), and then counts from 0 to 99, printing every number and calling `thread_yield` after each one. `main` creates the three threads, marks itself `FREE` and calls the scheduler. After a rebuild with `make qemu`, `uthread` printed the expected output; Figure 1.1 shows the beginning and Figure 1.2 the end.

![Figure 1.1 — start of uthread](screenshots/fig1.1_uthread_start.png)

*Figure 1.1 — Start of `uthread`: the three `started` lines, then the threads take turns in the order c, a, b.*

![Figure 1.2 — end of uthread](screenshots/fig1.2_uthread_end.png)

*Figure 1.2 — End of `uthread`: all three reach 99, print `exit after 100`, and the scheduler reports that no runnable thread is left.*

The order of the lines is not random and can be followed step by step. Main is `FREE`, so the first thread to run is `a`. It prints `started`, sees that `b` and `c` have not started, and yields to `b`, which does the same and yields to `c`. Thread `c` is the last one to start, so it is the only one that does not wait: it prints `thread_c 0` and yields. The scheduler looks after `c`, wraps around the table, skips the `FREE` slot of main and finds `a`, which was sleeping inside its waiting loop; `a` now sees both flags set and prints `thread_a 0`. Then `b` prints `thread_b 0`, and the round starts again at `c`. This is why every round reads c, a, b. The end of the output is also the normal one: after the last `exit after 100` all slots are `FREE`, so `thread_schedule` finds nobody and prints `no runnable threads`.

### 2.1. Observe: what does thread_switch save and load, and why ra?

`thread_switch` saves the 14 callee-saved registers of the running thread (`ra`, `sp`, `s0` to `s11`) into the context pointed to by `a0`, and loads the same 14 registers from the context pointed to by `a1`. Only these registers are needed because `thread_switch` is called like an ordinary C function: the compiler already treats `a0`–`a7` and `t0`–`t6` as destroyed by any call and saves what it needs of them on the stack before the call, while the callee-saved registers must come back unchanged, which is exactly what the switch has to guarantee for each thread separately.

`ra` is the register that moves execution to the other thread because the last instruction, `ret`, is a jump to the address in `ra`. By then `ra` already holds the *new* thread's value, so `ret` does not return to the old thread. For a thread that has run before, it returns to the place just after its own earlier call of `thread_switch` in `thread_schedule`, so the thread continues as if the call had simply returned. For a thread that has never run, it jumps to the function stored by `thread_create`. At the same moment the loaded `sp` puts the thread on its own stack, with its own local variables and return addresses. The switch itself is therefore only: store 14 registers, load 14 registers, jump through `ra`.

## Conclusion

The thread switch turned out to be much smaller than its reputation: fourteen stores, fourteen loads and a `ret`. Everything else is bookkeeping, which is the choice of the next thread in `thread_schedule` and the preparation of a first context in `thread_create`. The experiment showed that a thread is nothing but a stack plus a saved set of callee-saved registers, and that `ra` and `sp` are the two that decide where and on what stack the code continues. The kernel does the same with `swtch` to move between processes, and what stays in this laboratory work as a user-space toy is the same mechanism that runs the scheduler of a real operating system. The threads here are cooperative: one runs until it calls `thread_yield`, and nothing takes the processor away from it, so a switch can happen only at the places where the program asks for it. The pthread threads of Lab 17 are different: the kernel can interrupt them at any instruction and can run them on several cores at once, and this is exactly why `counter++` lost updates there and cannot lose them here.
