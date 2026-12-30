# KEB bootcamp exercises

These are my Python, data structures, and operating systems exercises from the K-Software Empowerment Bootcamp (KEB) at Inha University. I wrote them between January 15 and February 16, 2024. Most are class exercises, and some follow textbook problems.

| Folder | Topics |
| --- | --- |
| [`python`](python) | control flow, collections, functions, decorators, classes, modules |
| [`data_structures`](data_structures) | linked list, stack, graph search, sorting, dynamic programming |
| [`operating_systems`](operating_systems) | Linux system calls in C: processes, pipes, shared memory, message queues, threads, sockets |

## Where to start

- [`lowest_cost.py`](data_structures/day03/lowest_cost.py) finds the cheapest rail network between six cities. It removes the most expensive links as long as every city stays connected.
- [`fibonacci_dp.py`](data_structures/day05/fibonacci_dp.py) counts the work for the 30th Fibonacci number: 2,692,537 calls with plain recursion and 29 steps with dynamic programming.
- [`bfs_exercise.py`](data_structures/day05/bfs_exercise.py) solves [Baekjoon 18352](https://www.acmicpc.net/problem/18352) with breadth-first search.
- [`thserver.c`](operating_systems/day04/thserver.c) and [`thclient.c`](operating_systems/day04/thclient.c) are a small chat program over TCP that uses threads.

## Run

The Python files need only the standard library.

```bash
python data_structures/day05/fibonacci_dp.py
```

The C files need Linux and gcc. Start the server first, then the client in a second terminal.

```bash
cd operating_systems/day04
gcc -o thserver.out thserver.c -pthread
gcc -o thclient.out thclient.c -pthread
./thserver.out
./thclient.out 127.0.0.1
```

The message queue programs in `day03` also need `-lrt`. For the named pipe pair, start `named_pipe2_receive`, then run `named_pipe2_send` with the message as its argument.
