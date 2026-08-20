# CS5302 Operating Systems Lab – Experiment Programs

This repository contains the C programs, Bash shell scripts, and UNIX/Windows command references from the **OS MANUAL STUDENT COPY.pdf** uploaded for the CS5302 Operating Systems laboratory.

## Experiments
1. Installation of Windows Operating System
2. UNIX Commands and Shell Programming
3. System Calls: Fork, Exit, Getpid, Wait, Close
4. CPU Scheduling Algorithms
5. Inter Process Communication (IPC)
6. Semaphore Implementation
7. Banker's Algorithm
8. Deadlock Detection Algorithm
9. Threading
10. Paging Technique
11. Memory Allocation Methods
12. Page Replacement Algorithms
13. File Organization Techniques
14. File Allocation Strategies
15. Disk Scheduling Algorithms

## Content Beyond the Syllabus
- Virtual Machine Performance Analyzer
- CPU Scheduling Simulator
- Memory Management Visualizer
- Disk Scheduling Simulator
- Virtualization Used in Cloud-Based AI Platforms

## Compile examples
```bash
gcc program.c -o program
./program
```

For pthread:
```bash
gcc thread.c -o thread -pthread
./thread
```

For semaphore:
```bash
gcc semaphore.c -o semaphore -pthread
./semaphore
```

For shell scripts:
```bash
chmod +x script.sh
./script.sh
```

> The source is organized experiment-wise from the supplied manual. Some programs in the manual are demonstration/reference programs rather than full production simulators.
