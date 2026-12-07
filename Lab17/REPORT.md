# Operating Systems: Laboratory Work No. 17

**Threads Share Memory, and Race** (Track A: The Real OS, from the Outside, Linux)

**Elaborated by:** Veacheslav Morari, FAF-243
**Verified by:** Patricia Reţman

---

## Contents

- [Introduction](#introduction)
- [1. Shared and racing](#1-shared-and-racing)
- [2. Make it worse, then think](#2-make-it-worse-then-think)
- [Conclusion](#conclusion)

---

## Introduction

The lecture said that threads of one process share memory, which is both their power and their danger. The purpose of this laboratory work is to see both sides in one small program. Two threads read the same variable without any copying, and when both of them change it without protection, updates are silently lost. The work was done on Ubuntu 26.04 with `gcc` and the `pthread` library. The two programs are `fire.c` (two threads, Part 1) and `fire4.c` (the same program with four threads, Part 2).

## 1. Shared and racing

`fire.c` starts two threads. Each thread first prints the value of the global variable `counter` that it sees, then adds one to it a million times with `counter++`, without any lock. After the two threads are joined, the program prints the expected total, 2 000 000, next to the real value:

```
$ gcc -Wall -Wextra -pthread -o fire fire.c
$ ./fire
thread 2 sees counter = 0
thread 1 sees counter = 24176
expected: 2000000
counter:  1044115   (lost updates: the race)
$ ./fire
thread 1 sees counter = 0
thread 2 sees counter = 135602
expected: 2000000
counter:  1305378   (lost updates: the race)
$ ./fire
thread 1 sees counter = 0
thread 2 sees counter = 11121
expected: 2000000
counter:  1271125   (lost updates: the race)
```

Figure 1.1 shows the three runs.

![Figure 1.1 — fire, two threads, three runs](screenshots/fig1.1_fire_two_threads.png)

*Figure 1.1 — Three runs of `./fire`. The final counter is 1 044 115, 1 305 378 and 1 271 125: always below 2 000 000, and different every time.*

### 1.1. Observe: what does the non-zero counter prove?

In every run one of the two threads starts first and sees `counter = 0`, while the other one prints a non-zero value (24 176, 135 602, 11 121). The second thread did not start from zero: it found a number that the first thread had already written. That is only possible if both threads work on the **same** variable in the **same** memory. If each thread had its own copy, as two separate processes would after a `fork`, both would print 0 every time. The variable `counter` lives once, in the data segment of the process, and every thread of the process reads and writes that one location.

### 1.2. Observe: why is the final counter below 2 000 000 and different each run?

`counter++` looks like one operation in C, but the CPU performs three steps: **load** the value of `counter` from memory into a register, **add** one in the register, **store** the register back to memory. Two threads may interleave these steps. For example, `counter` is 42, thread 1 loads 42, thread 2 also loads 42, thread 1 stores 43, thread 2 stores 43. Two increments were made, but the counter grew by one only: one update is lost. In the three runs above between 695 000 and 956 000 of the 2 000 000 increments were lost, about a third to a half.

The result differs from run to run because the moments when the threads overlap are decided by the scheduler and by the timing of the two cores, and these are not the same in two runs. The result can never exceed 2 000 000, because a lost update can only make the counter smaller, never larger.

## 2. Make it worse, then think

`fire4.c` is the same program with four threads, and the expected total is therefore 4 000 000:

```
$ ./fire4
thread 1 sees counter = 0
thread 3 sees counter = 14339
thread 2 sees counter = 24337
thread 4 sees counter = 68169
expected: 4000000
counter:  2149341   (lost updates: the race)
```

Two more runs gave 1 296 042 and 1 284 130. Figure 2.1 shows the three runs.

![Figure 2.1 — fire4, four threads, three runs](screenshots/fig2.1_fire_four_threads.png)

*Figure 2.1 — Three runs of `./fire4`: 2 149 341, 1 296 042 and 1 284 130 instead of 4 000 000.*

The loss clearly gets bigger, as the table shows.

| Threads | Run | Counter | Lost increments | Lost share |
| --- | --- | --- | --- | --- |
| 2 | 1 | 1 044 115 | 955 885 | 47.8 % |
| 2 | 2 | 1 305 378 | 694 622 | 34.7 % |
| 2 | 3 | 1 271 125 | 728 875 | 36.4 % |
| 4 | 1 | 2 149 341 | 1 850 659 | 46.3 % |
| 4 | 2 | 1 296 042 | 2 703 958 | 67.6 % |
| 4 | 3 | 1 284 130 | 2 715 870 | 67.9 % |

In absolute numbers the loss is roughly two to four times bigger with four threads. As a share of the work, it is about the same in the first run (46 % against 48 %) and much bigger in the other two (about 68 % against 35 %). A telling detail is that in runs 2 and 3 of `fire4` the final counter, about 1.3 million, is about the same as in the two-thread program, although twice as many increments were made. In run 2 two different threads even printed the same starting value, 130 986, because they loaded the same memory cell at the same moment. With more threads there are more overlaps, and every overlap overwrites somebody else's work.

### 2.1. Observe: what single idea would stop the lost updates?

Make the three steps of `counter++` **indivisible**, that is, allow only one thread at a time to be inside the load–add–store sequence (mutual exclusion, for example a lock taken before `counter++` and released after it, or a single atomic add instruction).

## Conclusion

The two programs showed the same fact from two sides. A thread sees the changes of another thread immediately, with no copying or message passing, because all threads of a process share the same memory; this is what makes threads cheap and fast to cooperate. The same sharing makes an innocent `counter++` unsafe, because it is really load, add and store, and when two threads interleave these steps, updates are lost. The result is wrong, it changes at every run, and it gets worse as threads are added: with two threads about a third to a half of the increments disappeared, with four threads up to two thirds. A bug that depends on timing is hard to find by testing, which is why the cure must be a rule of the program and not luck: make the update indivisible. The next laboratory work builds that rule.
