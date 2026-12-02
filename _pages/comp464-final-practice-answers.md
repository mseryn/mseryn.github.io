---
layout: page
title: COMP 464 final practice answers
description: Practice problems for the final, with answers
permalink: /teaching/comp464/final-practice-answers/
giscus_comments: false
---

## MPI (5)

**M1.** Two ranks swap arrays with `MPI_Send` followed by `MPI_Recv`. It works when `n = 10`, but it hangs when `n = 10000000`. Why does the size matter?

**Answer:**

MPI usually buffers small messages (the eager protocol), so `MPI_Send` returns right away and both ranks move on to `MPI_Recv`. For large messages, MPI usually waits until the matching receive has been posted (the rendezvous protocol). Here both ranks sit in `MPI_Send`, each waiting for a receive the other never reaches, so the program deadlocks.

You can fix it with `MPI_Sendrecv`, with non-blocking calls, or by having one rank receive before it sends.

**M2.** Ring shift with a single `MPI_Sendrecv`.

**Answer:**

```c
int right = (rank + 1) % size;
int left  = (rank - 1 + size) % size;
MPI_Sendrecv(&x, 1, MPI_DOUBLE, right, 0,
             &y, 1, MPI_DOUBLE, left,  0,
             MPI_COMM_WORLD, MPI_STATUS_IGNORE);
```

Adding `size` before taking the remainder keeps `left` from going negative on rank 0.

**M3.** Ring shift with non-blocking calls.

**Answer:**

```c
MPI_Request reqs[2];
MPI_Irecv(&y, 1, MPI_DOUBLE, left,  0, MPI_COMM_WORLD, &reqs[0]);
MPI_Isend(&x, 1, MPI_DOUBLE, right, 0, MPI_COMM_WORLD, &reqs[1]);
/* other work goes here: don't read y, and don't change x */
MPI_Waitall(2, reqs, MPI_STATUSES_IGNORE);
```

Until `MPI_Waitall` returns, `y` may not have arrived yet and `x` may still be in the middle of being sent.

**M4.** Storing the maximum time on every rank.

**Answer:**

```c
double slowest;
MPI_Allreduce(&t, &slowest, 1, MPI_DOUBLE, MPI_MAX, MPI_COMM_WORLD);
```

`MPI_Reduce` stores the result only on the root. `MPI_Allreduce` stores it on every rank.

**M5.** Why call `MPI_Barrier` before the first `MPI_Wtime`?

**Answer:**

Ranks reach the timing code at different moments. The barrier lines them up so every rank starts its clock at the same time. Without it, each rank's measurement includes its own head start or delay, which makes the fastest and slowest times hard to compare.

## OpenMP (4)

**O1.** Choosing a schedule.

**Answer:**

1. `schedule(static)`. Equal blocks are already balanced, and static has the lowest overhead.
2. `schedule(static, 1)`, `dynamic`, or `guided`. With plain `static`, the last thread receives the most expensive iterations and finishes long after the others.
3. `schedule(dynamic)` or `guided`. Since the cost is unpredictable, the runtime assigns the next chunk to each thread as it finishes.

**O2.** Fixing the race.

**Answer:**

```c
long count = 0;
#pragma omp parallel for reduction(+:count)
for (long i = 0; i < N; i++)
    if (a[i] % 3 == 0) count++;
```

Each thread counts into its own private copy of `count`, and OpenMP adds the copies together at the end.

**O3.** Which thread finishes first and last.

**Answer:**

In this loop the early iterations do the most work. With four equal static blocks, thread 0 receives the heaviest block and finishes last, and thread 3 receives the lightest and finishes first. The work splits about 7 : 5 : 3 : 1.

**O4.** Reading the measurements.

**Answer:**

- Only about 2.3 CPUs were busy on average (16.0 / 7.0), not 4.
- The per-thread times match the 7 : 5 : 3 : 1 split from O3, so this is load imbalance caused by `schedule(static)`.
- Thread 0 sets the runtime, while thread 3 sits idle for about 6 s.
- Switch to `schedule(dynamic)` with a chunk size, `guided`, or `static, 1`.
- The total work doesn't change, so task-clock stays near 16 s, but elapsed time should drop to about 4 s (16 / 4).

## Performance and observability (3)

**P1.** Choosing a tool.

**Answer:**

1. Hardware counters. They're cheap to read, but they can misrepresent what the program is actually doing.
2. Software events. Print statements or log lines show the last point the program reached. How reliable they are depends on where you put them.
3. Tracing. A trace records exactly what the program did, in order, but it adds a lot of overhead.

**P2.** Which version is faster.

**Answer:**

Version A, by about 4 times (1.2 / 0.3). Both run the same instructions, but B needs about four times as many cycles to do it. The cache misses suggest B spends much of its time waiting on memory, for example by walking a row-major 2D array one column at a time.

**P3.** What each one uses observability data for.

**Answer:**

Answers will vary. Some examples:

- User: Why is my program slow? Where are the hotspots? How much memory do I actually need?
- System: Is this resource in use? Is a user misbehaving?
- Admin: Why did this node die? What should we buy next?

## Systems (3)

**S1.** Fastest to slowest.

**Answer:**

GPU HBM, DDR memory, node-local NVMe, home directory, parallel filesystem, archive.

On most HPC systems, GPU HBM, DDR memory, and node-local NVMe are wiped when your job ends.

**S2.** Moving 1 PB at 100 Gb/s.

**Answer:**

1 PB is 10^15 bytes, or 8 × 10^15 bits.

At 10^11 bits per second, that's 8 × 10^15 / 10^11 = 80,000 s, or about 22 hours.

**S3.** VMs, containers, Docker, and Apptainer.

**Answer:**

A virtual machine is isolated by the hypervisor. A container is isolated by the host operating system. Docker's usual setup needs root to start containers, and a shared machine can't grant root to every user. Apptainer runs containers as an ordinary user: you have the same permissions inside the container that you have outside it, and the admins configure the installation.

## Fault tolerance (7)

**F1.** Fault, error, or failure.

**Answer:**

1. Fault: the underlying cause
2. Error: part of the program's state is now wrong
3. Failure: the output is wrong

**F2.** Transient, intermittent, or permanent.

**Answer:**

1. Transient: it happens once and goes away
2. Intermittent: it comes and goes
3. Permanent: it stays broken until someone replaces it

**F3.** Making the loop restartable.

**Answer:**

```c
long N = 1000000000, K = 10000000, start = 0;
double sum = 0.0;
FILE *fp = fopen("state.txt", "r");
if (fp) {
    fscanf(fp, "%ld %lf", &start, &sum);
    fclose(fp);
}
for (long i = start; i < N; i++) {
    sum += work(i);
    if ((i + 1) % K == 0) {
        FILE *t = fopen("state.tmp", "w");
        fprintf(t, "%ld %.17g\n", i + 1, sum);
        fclose(t);
        rename("state.tmp", "state.txt");
    }
}
printf("sum = %f\n", sum);
```

Two values describe your progress: the next iteration to run (`i + 1`) and the sum so far. Writing the sum with `%.17g` keeps every digit of the double, so a restarted run ends with exactly the same answer as one that was never interrupted.

**F4.** Why use a temporary file.

**Answer:**

Opening `state.txt` for writing erases the old checkpoint right away. If the job is killed before the write finishes, `state.txt` is left empty or half-written, and the restart either loads bad values or starts over from the beginning.

With the temporary file, `state.txt` still contains the last complete checkpoint while `state.tmp` is being written. `rename` then replaces `state.txt` in a single step (it is atomic on POSIX filesystems), so at any moment there is always one complete checkpoint on disk.

**F5.** Checkpoint/restart vs. replication.

**Answer:**

Any two of these:

- Replication multiplies the cost of every job.
- HPC jobs are tightly coupled, so one dead rank stalls all the others. A replica doesn't keep the job running the way it would for independent web requests.
- Checkpoint/restart works with any application.

**F6.** What each tool does.

**Answer:**

- SCR: multi-level checkpointing from LLNL. It saves often to node-local storage and only occasionally to the parallel filesystem.
- VeloC: asynchronous checkpointing from Argonne and LLNL. The application pauses only while it writes to the fastest level, and a background process copies the checkpoint to slower levels.
- CRIU: system-level checkpoint and restore for a whole process, with no code changes.
- ULFM: a proposed MPI extension. When a rank fails, MPI calls return an error instead of ending the job, so the surviving ranks can revoke and shrink the communicator and keep going.
- ABFT: algorithm-based fault tolerance. Checksums built into the math find and fix bad values without going back to a checkpoint.

**F7.** The DRAIN state.

**Answer:**

DRAIN means the scheduler won't start new jobs on that node; an admin or an automatic health check has taken it out of service. Before resubmitting, figure out whether your job ended because of the machine (look for a `NODE_FAIL` state) or because of your own code (look for errors in your output). If the machine was at fault, resubmit, starting from your last checkpoint if you have one.
