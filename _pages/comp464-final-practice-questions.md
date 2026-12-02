---
layout: page
title: COMP 464 final practice problems
description: Practice problems for the final
permalink: /teaching/comp464/final-practice-questions/
giscus_comments: false
---

## MPI (5)

**M1.** Two ranks swap arrays using the code below. It works when `n = 10`, but it hangs when `n = 10000000`. Why does the size matter?

```c
int other = 1 - rank;
MPI_Send(out, n, MPI_INT, other, 0, MPI_COMM_WORLD);
MPI_Recv(in, n, MPI_INT, other, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

**M2.** Each rank stores a value in `double x`. Write a ring shift: each rank sends its `x` to the rank on its right and receives its left neighbor's value into `double y`. The last rank's right neighbor is rank 0. Use a single `MPI_Sendrecv`.

**M3.** Write the same ring shift as M2, this time with `MPI_Isend`, `MPI_Irecv`, and `MPI_Waitall`. Mark the spot where the rank could do other work while the messages are in flight. Which variables does that work need to leave alone?

**M4.** Each rank measures its own run time and stores it in `double t`. Write a single MPI call that computes the maximum of these times and stores the result on every rank, not only rank 0.

**M5.** When you time an MPI program, why is it a good idea to call `MPI_Barrier` right before the first `MPI_Wtime`?

## OpenMP (4)

**O1.** Which OpenMP schedule would you use for each of these loops, and why?

1. Every iteration does the same amount of work.
2. Iteration `i` does work proportional to `i`.
3. Each iteration takes an unpredictable amount of time.

**O2.** This loop counts the multiples of 3 in `a`, but it contains a race condition. Fix it with a reduction.

```c
long count = 0;
#pragma omp parallel for
for (long i = 0; i < N; i++)
    if (a[i] % 3 == 0) count++;
```

**O3.** In the loop below, iteration `i` runs the inner loop `N - i` times. You run it with 4 threads and `schedule(static)`. Which thread finishes first, and which finishes last? Roughly how is the work divided?

```c
#pragma omp parallel for reduction(+:total) schedule(static)
for (long i = 0; i < N; i++)
    for (long j = i; j < N; j++)
        total += 1.0 / (i + j + 1);
```

**O4.** You run the loop from O3 with 4 threads and collect these measurements:

- `perf stat` reports 16.0 s of task-clock and 7.0 s elapsed.
- Per-thread user time from `/proc` is 7.0, 5.0, 3.0, and 1.0 s for threads 0 through 3.

On average, how many CPUs were busy? What would you change in the code, and what elapsed time would you expect afterward?

## Performance and observability (3)

**P1.** Which kind of tool would you use in each case: hardware counters (`perf`, PAPI), software events (print statements, logs), or tracing? Explain the tradeoff you are making.

1. You want cache-miss counts for one loop and can't afford to slow it down much.
2. Your program crashes partway through, and you want to know how far it got.
3. You need the exact order in which every rank sent its messages.

**P2.** Two versions of the same loop execute the same number of instructions. `perf stat` shows version A at about 1.2 instructions per cycle with few cache misses, and version B at about 0.3 instructions per cycle with many cache misses. Which version is faster, by roughly how much, and what might be causing the difference?

**P3.** Users, the system itself, and admins all rely on observability data. For each, give one example of what they would use it to find out.

## Systems (3)

**S1.** For most HPC systems, put these in order from fastest to slowest, and mark the ones that are wiped when your job ends: GPU HBM, home directory, archive (tape), DDR memory, parallel filesystem, node-local NVMe.

**S2.** Roughly how long does it take to move 1 PB over a 100 Gb/s link, assuming full line rate and no overhead? Show your arithmetic.

**S3.** How is a virtual machine isolated from the host? How is a container isolated? Most large HPC systems don't allow Docker. Why not, and how does Apptainer avoid the problem?

## Fault tolerance (7)

**F1.** Classify each event as a fault, an error, or a failure:

1. A cosmic ray flips a bit in memory.
2. The flipped bit changes a value in your array.
3. Your program prints the wrong answer.

**F2.** Classify each fault as transient, intermittent, or permanent:

1. A cosmic ray flips a bit in memory.
2. A loose cable drops packets on hot days.
3. A DIMM dies.

**F3.** The loop below runs for a long time, and you want it to survive being killed. Add an application-level checkpoint: save progress to `state.txt` every 10,000,000 iterations, and when the program starts, load `state.txt` if it exists. You can assume `work(i)` is already written.

```c
long N = 1000000000;
double sum = 0.0;
for (long i = 0; i < N; i++)
    sum += work(i);
printf("sum = %f\n", sum);
```

**F4.** In F3, the checkpoint is written to `state.tmp` and then renamed to `state.txt`. Why not just open `state.txt` and write to it directly? Consider what happens if the job is killed partway through writing a checkpoint.

**F5.** Give two reasons HPC centers rely on checkpoint/restart instead of replication (running multiple copies of every job).

**F6.** In a line each, describe what these do: SCR, VeloC, CRIU, ULFM, and ABFT.

**F7.** Your Slurm job ends early, and `sinfo` shows your node in the DRAIN state. What does DRAIN mean, and what should you check before you resubmit?
