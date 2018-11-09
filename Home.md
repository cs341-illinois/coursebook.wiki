
# Home

Welcome to Angrave's crowd-sourced System Programming wiki-book!
This wiki is being built by students and faculty from the University of Illinois and is a crowd-source authoring experiment by Lawrence Angrave from CS @ Illinois.

This book is an introduction to programming in C, and system programming (processes, threads, synchronization, networking and more!). We assume you've already had some programming experience, in an earlier computer science course.


## 1. [Introduction](/Introduction.md)

## 2. [C Programming Language](/Introc.md)
* History of C
* Features
* Crash course intro to C
* Preprocessor
* Language Facilities
* Common C Functions
* System Calls
* C Memory Model
* Pointers
* Shell
* Common Bugs
* Logic and Program flow mistakes
* Topics
* Questions/Exercises

## 3. [Processes](/Processes.md)
* Processes
* Process Contents
* Intro to Fork
* Waiting and Execing
* exec
* The fork-exec-wait Pattern
* Further Reading
* Questions/Exercises

## 4. [Memory Allocators](/Malloc.md)
* Introduction
* C Memory Allocation Functions
* Intro to Allocating
* Memory Allocator Tutorial
* Case study: Buddy Allocator (an example of a segregated list)
* Further Reading
* Topics
* Questions/Exercises

## 5. [Threads](/Threads.md)
* Processes vs threads
* Thread Internals
* Simple Usage
* Pthread Functions
* Race Conditions
* Topics
* Questions

## 6. [Synchronization](/Synchronization.md)
* Mutex
* Semaphores
* Condition Variables
* Thread Safe Data Structures
* Candidate Solutions
* Working Solutions
* Implementing Counting Semaphore
* Ring Buffer
* Process Synchronization
* External Resources
* Topics
* Questions

## 7. [Deadlock](/Deadlock.md)
* Resource Allocation Graphs
* Coffman conditions
* Approaches to solving deadlock
* Dining Philosophers
* Viable Solutions
* Topics
* Questions

## 8. [Scheduling](/Scheduling.md)
* Measurements
* Measures of Efficiency
* Scheduling Algorithms
* Topics
* Questions

## 9. [Interprocess Communication](/Ipc.md)
* MMU and Translating Addresses
* Advanced Frames and Page Protections
* Pipes
* Named Pipes

## 10. [Networking](/Networking.md)
* The OSI Model
* Layer 3: The Internet Protocol
* Layer 4: TCP and Client
* Layer 4: TCP Server
* Layer 4: UDP
* Layer 7: HTTP
* Nonblocking IO
* epoll
* Remote Procedure Calls
* Topics
* Questions

## 11. [Filesystems](/Filesystems.md)
* What is a filesystem?
* Storing data on disk
* Permissions and bits
* Virtual filesystems and other filesystems
* Memory Mapped IO
* Reliable Single Disk Filesystems
* Under construction - Simple Filesystem Model
* Topics
* Questions

## 12. [Signals](/Signals.md)
* The Deep Dive of Signals
* Sending Signals
* Handling Signals
* Signal Disposition
* Disposition in Child Processes (No Threads)
* Signals in a multithreaded program
* Topics
* Questions

## 13. [Review](/Review.md)
* C
* Threading
* Deadlock
* IPC
* Processes
* Mapped Memory
* Networking
* Signals

## 14. [Appendix](/Appendix.md)
* The Hitchhiker’s Guide to Debugging C Programs
* Valgrind
* GDB
* Shell
* Stack Smashing
* Assorted Man Pages
* System Programming Jokes
