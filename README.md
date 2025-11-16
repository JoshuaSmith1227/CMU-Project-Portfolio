# CMU: Core Engineering Projects

This repository contains high-level summaries of my most significant academic projects from the Carnegie Mellon Electrical and Computer Engineering/ Computer Science curriculum.

The full source code for these projects is kept in private repositories to maintain academic integrity, as projects are often reused in coursework.

**I am happy to provide private repository access or conduct a 1-on-1 code walkthrough for evaluation purposes upon request.**

## 1. Unix Shell with Job Control (Language: C)
* **Course:** 18-213: Introduction to Computer Systems
* **Challenge:** Built a fully-functional Unix shell from scratch supporting process management, job control, signal handling, and I/O redirection.
* **Technical Solution:**
    * Implemented comprehensive signal handlers for SIGCHLD, SIGINT, and SIGTSTP to manage process lifecycle, reap zombie processes using `waitpid()`, and forward signals to process groups.
    * Designed race-condition-free code using `sigprocmask()` for signal blocking and `sigsuspend()` for atomic waiting, ensuring job list consistency across asynchronous signal handlers.
    * Utilized process groups (`setpgid()`) to isolate jobs and enable group-wide signal delivery via `kill(-pid, signal)`.
    * Implemented I/O redirection using `dup2()` for child processes and direct file descriptor passing for built-in commands.
* **Relevance:** This project demonstrates mastery of systems programming concepts including process control, asynchronous signal handling, and concurrent programmingfor building robust system software.

## 2. Dynamic Memory Allocator (Language: C)

* **Course:** 18-213: Introduction to Computer Systems (or similar)
* **Challenge:** Designed and implemented a custom, high-performance dynamic memory allocator (`malloc`, `free`, `realloc`) in C from scratch.
* **Technical Solution:**
    * Implemented an explicit, segregated free list to optimize for different block sizes and reduce search time.
    * Utilized immediate block coalescing to minimize external fragmentation.
* **Relevance:** This project demonstrates deep, low-level understanding of memory management, pointer manipulation, and performance optimization.

---

## 3. Lightweight C JVM Interpreter (Language: C)

* **Challenge:** Designed and implemented a virtual machine in C capable of executing a subset of Java bytecode.
* **Technical Solution:**
    * Integrated core features for low-level system visibility and state tracking (operand stacks, program counters, call stacks).
    * Supported dynamic memory allocation and robust error handling.
* **Relevance:** Proves deep understanding of system architecture, state machines, and building complex, fault-tolerant systems.

---

## 4. Data Compressor (Language: C)

* **Challenge:** Developed a file compression program in C using Huffman coding.
* **Technical Solution:**
    * Leveraged prefix-free encoding with Huffman trees and priority queues for optimal performance.
    * Achieved up to a 70% compute resource optimization (compression ratio).
* **Relevance:** Demonstrates knowledge of classic performance algorithms and data optimization.

---

## 5. Bluetooth Communication System (Language: System Verilog)

* **Challenge:** Designed a reliable, real-time wireless communication system on an FPGA, including hardware-level data integrity checks.
* **Technical Solution:**
    * Implemented a System Verilog hardware thread for UART serial transmission and reception on a Boolean FPGA board.
    * Built a Bluetooth-enabled receiver with SECDED (Single-Error Correction, Double-Error Detection) for robust, real-time error correction.
* **Relevance:** Demonstrates proficiency in hardware-software co-design, FPGA programming, and low-level data transmission protocols.
