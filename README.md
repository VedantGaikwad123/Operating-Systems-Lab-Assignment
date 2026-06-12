# Operating Systems Lab Programs

A collection of C programs and Shell scripts implementing core Operating System concepts — CPU scheduling, page replacement algorithms, process management, threading, and shell scripting.

---

## 📁 Directory Structure

```
OS/
├── CPU Scheduling
│   ├── FirstComeFirstServed.c      — First Come First Served (FCFS)
│   ├── ShortestJobFirst.c          — Shortest Job First (SJF)
│   ├── RoundRobin.c                — Round Robin (RR)
│   └── Priority.c                  — Priority Scheduling
│
├── Page Replacement
│   ├── FirstInFirstOut.c           — First In First Out (FIFO)
│   ├── LeastRecentlyUsed.c         — Least Recently Used (LRU)
│   └── OptimalPageReplacement.c    — Optimal Page Replacement
│
├── Process & Thread Management
│   ├── ForkSystemCall.c            — fork() System Call
│   ├── ExecSystemCall.c            — exec() System Call
│   ├── WaitSystemCall.c            — wait() System Call
│   ├── ProcessStatus.c             — Process Status (ps command)
│   └── PthreadCreation.c           — POSIX Thread Creation
│
└── Shell Scripts
    ├── calculator.sh               — Basic Arithmetic Calculator
    ├── DiskMonitor.sh              — Disk Usage Monitor with Alert
    └── FileOperationsMenu.sh       — File Operations Menu (Create/Delete/Copy/List)
```

---

## 🖥️ CPU Scheduling Algorithms

### First Come First Served (`FirstComeFirstServed.c`)
- **Concept:** Processes are executed in the order they arrive.
- **Non-preemptive** scheduling.
- Computes: Completion Time (CT), Waiting Time (WT), Turnaround Time (TAT).
- **Input:** Number of processes, Arrival Time, Burst Time.

### Shortest Job First (`ShortestJobFirst.c`)
- **Concept:** Process with the smallest burst time is scheduled first.
- **Non-preemptive** scheduling.
- Processes sorted by Burst Time before execution.
- **Input:** Number of processes, Burst Time.

### Round Robin (`RoundRobin.c`)
- **Concept:** Each process is given a fixed time quantum in a cyclic order.
- **Preemptive** scheduling.
- Remaining time tracked per process; finished when remaining time = 0.
- **Input:** Number of processes, Burst Time, Time Quantum.

### Priority Scheduling (`Priority.c`)
- **Concept:** Process with the highest priority (lowest number) runs first.
- **Non-preemptive** scheduling.
- Processes sorted by priority before execution.
- **Input:** Number of processes, Burst Time, Priority.

---

## 📄 Page Replacement Algorithms

### First In First Out (`FirstInFirstOut.c`)
- **Concept:** The oldest page in memory is replaced first.
- Uses a circular queue (pointer-based) to track page insertion order.
- **Input:** Page reference string, Number of frames.
- **Output:** Total page faults.

### Least Recently Used (`LeastRecentlyUsed.c`)
- **Concept:** The page that was used least recently is evicted.
- Tracks access timestamps per frame.
- **Input:** Page reference string, Number of frames.
- **Output:** Total page faults.

### Optimal Page Replacement (`OptimalPageReplacement.c`)
- **Concept:** Evicts the page that will not be used for the longest time in the future.
- Looks ahead in the reference string to determine the best victim.
- **Input:** Page reference string, Number of frames.
- **Output:** Total page faults.

---

## ⚙️ Process & Thread Management

### ForkSystemCall (`ForkSystemCall.c`)
- Demonstrates the `fork()` system call.
- Creates a child process; both parent and child print their PIDs.

### ExecSystemCall (`ExecSystemCall.c`)
- Demonstrates the `exec()` family via `execlp()`.
- Replaces the current process image with the `ls -l` command.

### WaitSystemCall (`WaitSystemCall.c`)
- Demonstrates the `wait()` system call.
- Parent process blocks until the child process finishes execution.

### ProcessStatus (`ProcessStatus.c`)
- Uses `system("ps -aux")` to list all currently running processes.

### PthreadCreation (`PthreadCreation.c`)
- Demonstrates POSIX thread creation using `pthread_create()` and `pthread_join()`.
- A separate thread runs `thread_function()` and prints a message.
- **Compile with:** `gcc PthreadCreation.c -o PthreadCreation -lpthread`

---

## 🐚 Shell Scripts

### calculator.sh
- Basic arithmetic calculator.
- Supports: `+`, `-`, `*`, `/` operations.
- **Run:** `bash calculator.sh`

### DiskMonitor.sh
- Monitors disk usage of a specified partition.
- Sends a warning message if usage exceeds the configured threshold (default: 80%).
- Logs alerts to `~/disk_monitor.log`.
- **Run:** `bash DiskMonitor.sh`

### FileOperationsMenu.sh
- Interactive menu-driven shell script for file operations.
- Options: Create, Delete, Copy, List files.
- Loops until the user selects Exit.
- **Run:** `bash FileOperationsMenu.sh`

---

## 🔧 How to Compile and Run (C Programs)

### Prerequisites
- GCC compiler (`gcc`)
- Linux / WSL / macOS terminal

### Compile
```bash
gcc <filename>.c -o <output_name>
```

### Run
```bash
./<output_name>
```

### Example
```bash
gcc FirstComeFirstServed.c -o FirstComeFirstServed
./FirstComeFirstServed
```

For the pthread program:
```bash
gcc PthreadCreation.c -o PthreadCreation -lpthread
./PthreadCreation
```

---

## 📚 Concepts Covered

| Category              | Concept                            | File                              |
|-----------------------|------------------------------------|-----------------------------------|
| CPU Scheduling        | First Come First Served            | `FirstComeFirstServed.c`          |
| CPU Scheduling        | Shortest Job First                 | `ShortestJobFirst.c`              |
| CPU Scheduling        | Round Robin                        | `RoundRobin.c`                    |
| CPU Scheduling        | Priority Scheduling                | `Priority.c`                      |
| Page Replacement      | First In First Out                 | `FirstInFirstOut.c`               |
| Page Replacement      | Least Recently Used                | `LeastRecentlyUsed.c`             |
| Page Replacement      | Optimal Page Replacement           | `OptimalPageReplacement.c`        |
| Process Management    | Fork System Call                   | `ForkSystemCall.c`                |
| Process Management    | Exec System Call                   | `ExecSystemCall.c`                |
| Process Management    | Wait System Call                   | `WaitSystemCall.c`                |
| Process Management    | Process Status                     | `ProcessStatus.c`                 |
| Thread Management     | POSIX Thread Creation              | `PthreadCreation.c`               |
| Shell Scripting       | Arithmetic Calculator              | `calculator.sh`                   |
| Shell Scripting       | Disk Usage Monitor                 | `DiskMonitor.sh`                  |
| Shell Scripting       | File Operations Menu               | `FileOperationsMenu.sh`           |
