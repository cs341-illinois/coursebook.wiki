-   [Threads](#threads)
    -   [Processes vs threads](#processes-vs-threads)
    -   [Thread Internals](#thread-internals)
    -   [Simple Usage](#simple-usage)
    -   [Pthread Functions](#more-pthread-functions)
    -   [Race Conditions](#race-conditions)
        -   [Embarrassingly Parallel Problems](#embarrassingly-parallel-problems)
        -   [Extra: Scheduling](#scheduling)
        -   [Other Problems](#other-problems)
        -   [Further Reading](#further-reading)
    -   [Topics](#topics)
    -   [Questions](#questions)

\[1\]\[\] <span> </span>

Threads
=======

<span>**If you think your programs were not working before, just wait until they crash ten times as fast** - **Bhuvy**</span>

A thread is short for ‘thread-of-execution’. It represents the sequence of instructions that the CPU has (and will) execute. To remember how to return from function calls, and to store the values of automatic variables and parameters a thread uses a stack. A thread is a process (meaning that creating a thread is similar to <span>`fork`</span>) except there is **no copying** meaning no copy on write. What this allows is for a process to share the same address space, variables, heap, file descriptors and etc. The actual system call to create a thread is similar to <span>`fork`</span>; it’s <span>`clone`</span>. We won’t go into the specifics but you can read the [man pages](http://man7.org/linux/man-pages/man2/clone.2.html) keeping in mind that it is outside the direct scope of this course. LWP or threads are preferred to forking for a lot of scenarios because there is a lot less overhead creating them. But in some cases (notably python uses this) multiprocessing is the way to make your code faster.

Processes vs threads
--------------------

Creating separate processes is useful when

-   When more security is desired. For example, Chrome browser uses different processes for different tabs.

-   When running an existing and complete program then a new process is required (e.g. starting ‘gcc’)

-   When you are running into synchronization primitives and each process is operating on something in the system.

-   When you have too many threads – the kernel tries to schedule all the threads near each other which could cause more harm than good.

-   When you don’t want to worry about race conditions

-   If one thread blocks in a task (say IO) then all threads block. Processes don’t have that same restriction.

-   When the amount of communication is minimal enough that simple IPC needs to be used.

On the other hand, creating threads is more useful when

-   You want to leverage the power of a multi-core system to do one task

-   When you can’t deal with the overhead of processes

-   When you want communication between the processes simplified

-   When you want to threads to be part of the same process

Thread Internals
----------------

Your main function and other functions you might call has automatic variables. We will store them in memory using a stack and keep track of how large the stack is by using a simple pointer (the “stack pointer”). If the thread calls another function, we move our stack pointer down, so that we have more space for parameters and automatic variables. Once it returns from a function, we can move the stack pointer back up to its previous value. We keep a copy of the old stack pointer value - on the stack! This is why returning from a function is very quick - it’s easy to ‘free’ the memory used by automatic variables - we just need to change the stack pointer.

In a multi threaded program, there are multiple stack but only one address space. The pthread library allocates some stack space (either in the heap or using a part of the main program’s stack) and uses the <span>`clone`</span> function call to start the thread at that stack address.

![Thread address space](https://raw.githubusercontent.com/illinois-cs241/coursebook/master/threads/images/thread_stack.png)

You can have more than one thread running inside a process. You get the first thread for free! It runs the code you write inside ‘main’. If you need more threads you can call <span>`pthread_create`</span> to create a new thread using the pthread library. You’ll need to pass a pointer to a function so that the thread knows where to start.

The threads you create all live inside the same virtual memory because they are part of the same process. Thus they can all see the heap, the global variables and the program code etc. Thus you can have two (or more) CPUs working on your program at the same time and inside the same process. It’s up to the operating system to assign the threads to CPUs. If you have more active threads than CPUs then the kernel will assign the thread to a CPU for a short duration (or until it runs out of things to do) and then will automatically switch the CPU to work on another thread. For example, one CPU might be processing the game AI while another thread is computing the graphics output.

Simple Usage
------------

To use pthreads you will need to include <span>`pthread.h`</span> and compile with <span>`-pthread`</span> (or <span>`-lpthread`</span>) compiler option. This option tells the compiler that your program requires threading support. To create a thread use the function <span>`pthread_create`</span>. This function takes four arguments:

``` c
int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                   void *(*start_routine) (void *), void *arg);
```

-   The first is a pointer to a variable that will hold the id of the newly created thread.

-   The second is a pointer to attributes that we can use to tweak and tune some of the advanced features of pthreads.

-   The third is a pointer to a function that we want to run

-   Fourth is a pointer that will be given to our function

The argument <span>`void *(*start_routine) (void *)`</span> is difficult to read! It means a pointer that takes a <span>`void *`</span> pointer and returns a <span>`void *`</span> pointer. It looks like a function declaration except that the name of the function is wrapped with <span>`(* .... )`</span>

``` c
#include <stdio.h>
#include <pthread.h>
// remember to set compilation option -pthread

void *busy(void *ptr) {
// ptr will point to "Hi"
    puts("Hello World");
    return NULL;
}
int main() {
    pthread_t id;
    pthread_create(&id, NULL, busy, "Hi");
    void *result;
    pthread_join(id, &result);
}
```

In the above example, <span>`result`</span> will be <span>`null`</span> because the busy function returned <span>`null`</span>. We need to pass the address-of result because <span>`pthread_join`</span> will be writing into the contents of our pointer.

Pthread Functions
-----------------

-   <span>`pthread_create`</span>. Creates a new thread. Every thread that gets created gets a new stack. For example if you call <span>`pthread_create`</span> twice, Your process will contain three stacks - one for each thread. The first thread is created when the process starts, and you created two more. Actually there can be more stacks than this, but let’s keep it simple. The important idea is that each thread requires a stack because the stack contains automatic variables and the old CPU PC register, so that it can back to executing the calling function after the function is finished.

-   <span>`pthread_cancel`</span> stops a thread. Note the thread may not actually be stopped immediately. For example it can be terminated when the thread makes an operating system call (e.g. <span>`write`</span>). In practice, <span>`pthread_cancel`</span> is rarely used because it does not give a thread an opportunity to clean up after itself (for example, it may have opened some files). An alternative implementation is to use a boolean (int) variable whose value is used to inform other threads that they should finish and clean up.

-   <span>`pthread_exit(void *)`</span> stops the calling thread meaning the thread never returns after calling <span>`pthread_exit`</span>. The pthread library will automatically finish the process if there are no other threads running. <span>`pthread_exit(...)`</span> is equivalent to returning from the thread’s function; both finish the thread and also set the return value (void \*pointer) for the thread. Calling <span>`pthread_exit`</span> in the the <span>`main`</span> thread is a common way for simple programs to ensure that all threads finish. For example, in the following program, the <span>`myfunc`</span> threads will probably not have time to get started. On the other hand <span>`exit()`</span> exits the entire process and sets the processes exit value. This is equivalent to <span>`return ();`</span> in the main method. All threads inside the process are stopped. Note the <span>`pthread_exit`</span> version creates thread zombies, however this is not a long-running processes, so we don’t care.

    ``` c
    int main() {
      pthread_t tid1, tid2;
      pthread_create(&tid1, NULL, myfunc, "Jabberwocky");
      pthread_create(&tid2, NULL, myfunc, "Vorpel");
      if (keep_threads_going) {
        pthread_exit(NULL); 
      } else {
        exit(42); //or return 42;
      }

      // No code is run after exit
    }
    ```

-   <span>`pthread_join()`</span> waits for a thread to finish and records its return value. Finished threads will continue to consume resources. Eventually, if enough threads are created, <span>`pthread_create`</span> will fail. In practice, this is only an issue for long-running processes but is not an issue for simple, short-lived processes as all thread resources are automatically freed when the process exits. This is equivalent to turning your children into zombies, so keep this in mind for long running processes. In the exit example, we could also wait on all the threads.

    ``` c
    // ...
      void* result;
      pthread_join(tid1, &result);
      pthread_join(tid2, &result); 
      return 42;
    // ...
    ```

-   You’ve heard about this already, but how can a thread be terminated?

    -   Returning from the thread function

    -   Calling <span>`pthread_exit`</span>

    -   Cancelling the thread with <span>`pthread_cancel`</span>

    -   Terminating the process (e.g. SIGTERM); exit(); returning from <span>`main`</span>

    -   Unplugging your computer

Race Conditions
---------------

Race conditions are whenever the outcome of a program is determined by its sequence of events determined by the processor. This means that the execution of the code is non-deterministic. Meaning that the same program can run multiple times and depending on how the kernel schedules the threads could produce inaccurate results. The following is the cannonical race condition.

``` c
  void *thread_main(void *data) {
    int *int_ptr = data;
    *int_ptr += *int_ptr;
    return NULL;
  }

  int main() {
    int data = 1;
    pthread_t one, two;
    pthread_create(&one, NULL, thread_main, &data);
    pthread_create(&two, NULL, thread_main, &data);
    pthread_join(one, NULL);
    pthread_join(two, NULL);
    printf("%d\n", data);
    return 0;
  }
```

Breaking down the assembly there are many different accesses of the code. We will assume that data is stored in the <span>`eax`</span> register. The code to increment is the following with no optimization (assume int\_ptr contains eax).

    mov     eax, DWORD PTR [rbp-4]
    add     eax, eax
    mov     DWORD PTR [rbp-4], eax

This is a fine access pattern

|           Thread 1           |           Thread 2           |
|:----------------------------:|:----------------------------:|
| mov eax, DWORD PTR \[rbp-4\] |                              |
|         add eax, eax         |                              |
| mov DWORD PTR \[rbp-4\], eax |                              |
|                              | mov eax, DWORD PTR \[rbp-4\] |
|                              |         add eax, eax         |
|                              | mov DWORD PTR \[rbp-4\], eax |

This access pattern will cause the variable <span>`data`</span> to be 4. The problem is when the instructions are executed in parallel.

|           Thread 1           |           Thread 2           |
|:----------------------------:|:----------------------------:|
| mov eax, DWORD PTR \[rbp-4\] | mov eax, DWORD PTR \[rbp-4\] |
|         add eax, eax         |         add eax, eax         |
| mov DWORD PTR \[rbp-4\], eax | mov DWORD PTR \[rbp-4\], eax |

This access pattern will cause the variable <span>`data`</span> to be 2. This is undefined behavior and a race condition. What we want is one thread to access the part of the code at a time.

Here is another small race condition. The following code is supposed to start ten threads with values 0,1,2,3,…9 However, when run prints out <span>`1 7 8 8 8 8 8 8 8 10`</span>! Can you see why?

``` c
#include <pthread.h>
void* myfunc(void* ptr) {
    int i = *((int *) ptr);
    printf("%d ", i);
    return NULL;
}

int main() {
    // Each thread gets a different value of i to process
    int i;
    pthread_t tid;
    for(i =0; i < 10; i++) {
        pthread_create(&tid, NULL, myfunc, &i); // ERROR
    }
    pthread_exit(NULL);
}
```

The above code suffers from a <span>`race condition`</span> - the value of i is changing. A race condition simply put is a sequence of instructions that shouldn’t be executed by two threads at once. The new threads start later (in the example output the last thread starts after the loop has finished). To overcome this race-condition, we will give each thread a pointer to it’s own data area. For example, for each thread we may want to store the id, a starting value and an output value. We will instead treat i as a pointer and cast it by value.

``` c
void* myfunc(void* ptr) {
    int data = ((int) ptr);
    printf("%d ", data);
    return NULL;
}

int main() {
    // Each thread gets a different value of i to process
    int i;
    pthread_t tid;
    for(i =0; i < 10; i++) {
        pthread_create(&tid, NULL, myfunc, (void *)i);
    }
    pthread_exit(NULL);
}
```

Race conditions aren’t just in our code; they can be in provided code Some functions like <span>`asctime`</span>, <span>`getenv`</span>, <span>`strtok`</span>, <span>`strerror`</span> not thread-safe. Let’s look at a simple function that is also not ‘thread-safe’ The result buffer could be stored in global memory. This is good - we wouldn’t want to return a pointer to an invalid address on the stack, but there’s only one result buffer in the entire memory. If two threads were to use it at the same time then one would corrupt the other:

``` c
char *to_message(int num) {
    char static result [256];
    if (num < 10) sprintf(result, "%d : blah blah" , num);
    else strcpy(result, "Unknown");
    return result;
}
```

There are ways around this like using synchronization locks, to be explained later. These are used to prevent race conditions and ensure proper synchronization between threads running in the same program. In addition, these locks are conceptually identical to the primitives used inside the kernel.

In case you were wondering, you can fork inside a process with multiple threads! However, the child process only has a single thread, which is a clone of the thread that called <span>`fork`</span>. We can see this as a simple example, where the background threads never print out a second message in the child process.

``` c
#include <pthread.h>
#include <stdio.h>
#include <unistd.h>

static pid_t child = -2;

void *sleepnprint(void *arg) {
  printf("%d:%s starting up...\n", getpid(), (char *) arg);

  while (child == -2) {sleep(1);} /* Later we will use condition variables */

  printf("%d:%s finishing...\n",getpid(), (char*)arg);

  return NULL;  
}
int main() {
  pthread_t tid1, tid2;
  pthread_create(&tid1,NULL, sleepnprint, "New Thread One");
  pthread_create(&tid2,NULL, sleepnprint, "New Thread Two");
  
  child = fork();
  printf("%d:%s\n",getpid(), "fork()ing complete");
  sleep(3);
    
  printf("%d:%s\n",getpid(), "Main thread finished");
  
  pthread_exit(NULL);
  return 0; /* Never executes */
}
```

    8970:New Thread One starting up...
    8970:fork()ing complete
    8973:fork()ing complete
    8970:New Thread Two starting up...
    8970:New Thread Two finishing...
    8970:New Thread One finishing...
    8970:Main thread finished
    8973:Main thread finished

In practice, creating threads before forking can lead to unexpected errors because (as demonstrated above) the other threads are immediately terminated when forking. Another thread might have just lock a mutex like by calling malloc and never unlock it again. Advanced users may find <span>`pthread_atfork`</span> useful however we suggest you usually try to avoid creating threads before forking unless you fully understand the limitations and difficulties of this approach.

### Embarrassingly Parallel Problems

The study of parallel algorithms has exploded over the past few years. An embarrassingly parallel problem is any problem that needs little effort to turn parallel. A lot of them have some synchronization concepts with them but not always. You already know a parallelizable algorithm, Merge Sort!

``` c
void merge_sort(int *arr, size_t len){
   if(len > 1){
   //Mergesort the left half
   //Mergesort the right half
   //Merge the two halves
   }
```

With your new understanding of threads, all you need to do is create a thread for the left half, and one for the right half. Given that your CPU has multiple real cores, you will see a speedup in accordance with [Amdahl’s Law](https://en.wikipedia.org/wiki/Amdahl's_law). The time complexity analysis gets interesting here as well. The parallel algorithm runs in \(O(\log^3(n))\) running time because we the analysis assumes that we have a lot of cores.

In practice though, we typically do two changes. One, once the array gets small enough, we ditch the parallel mergesort algorithm and do a quicksort or other algorithm that works fast on small arrays (something something cache coherency). The other thing that we know is that CPUs don’t have infinite cores. To get around that, we typically keep a worker pool. You won’t see the speedup right away because of things like cache coherency and scheduling extra threads.

Another embarrisingly parallel problem is parallel map. Say we want to apply a function to an entire array, one element at a time.

``` c
int *map(int (*func)(int), int *arr, size_t len){
  int *ret = malloc(len*sizeof(*arr));
  for(size_t i = 0; i < len; ++i) {
    ret[i] = func(arr[i]);
  }
  return ret;
}
```

Since none of the elements depend on any other element, how would you go about parallelizing this? What do you think would be the best way to split up the work between threads.

### Extra: Scheduling

There are a few ways to split up the work.

-   <span>`static scheduling`</span> break up the problems into fixed size chunks (predetermined) and have each thread work on each of the chunks. This works well when each of the subproblems take roughly the same time because there is no additional overhead. All you need to do is write a loop and give the map function to each subarray.

-   <span>`dynamic scheduling`</span> as a new problem becomes available have a thread serve it. This is useful when you don’t know how long the scheduling will take

-   <span>`guided scheduling`</span> This is a mix of the above with a mix of the benefits and the tradeoffs. You start with a static scheduling and move slowly to dynamic if needed

-   <span>`runtime scheduling`</span> You have absolutely no idea how long the problems are going to take. Instead of deciding it yourself, let the program decide what to do!

[source](https://software.intel.com/en-us/articles/openmp-loop-scheduling), but no need to memorize.

The above link references openmp. Openmp is a standard that is an alternative to pthreads. For example here is how to parallelize a for loop

``` c
#pragma omp parallel for 
  for (int i = 0; i < n; i++) {
     // Do stuff
  }

// Specify the scheduling as follows
// #pragma omp parallel for scheduling(static)
```

Static scheduling will divide the problem into fixed size chunks Dynamic scheduling will give a job once the loop is over Guided scheduling is Dynamic with chunks Runtime is a whole bag of worms.

### Other Problems

From [Wikipedia](https://en.wikipedia.org/wiki/Embarrassingly_parallel)

-   Serving static files on a webserver to multiple users at once.

-   The Mandelbrot set, Perlin noise and similar images, where each point is calculated independently.

-   Rendering of computer graphics. In computer animation, each frame may be rendered independently (see parallel rendering).

-   Brute-force searches in cryptography.

-   Notable real-world examples include distributed.net and proof-of-work systems used in cryptocurrency.

-   BLAST searches in bioinformatics for multiple queries (but not for individual large queries)

-   Large scale facial recognition systems that compare thousands of arbitrary acquired faces (e.g., a security or surveillance video via closed-circuit television) with similarly large number of previously stored faces (e.g., a rogues gallery or similar watch list).

-   Computer simulations comparing many independent scenarios, such as climate models.

-   Evolutionary computation metaheuristics such as genetic algorithms.

-   Ensemble calculations of numerical weather prediction.

-   Event simulation and reconstruction in particle physics.

-   The marching squares algorithm

-   Sieving step of the quadratic sieve and the number field sieve.

-   Tree growth step of the random forest machine learning technique.

-   Discrete Fourier Transform where each harmonic is independently calculated.

### Further Reading

-   [man page](http://man7.org/linux/man-pages/man3/pthread_create.3.html)

-   [pthread reference guide](http://man7.org/linux/man-pages/man7/pthreads.7.html)

-   [Concise third party sample code explaining create, join and exit](http://www.thegeekstuff.com/2012/04/terminate-c-thread/)

Topics
------

-   pthread lifecycle

-   Each thread has a stack

-   Capturing return values from a thread

-   Using <span>`pthread_join`</span>

-   Using <span>`pthread_create`</span>

-   Using <span>`pthread_exit`</span>

-   Under what conditions will a process exit

Questions
---------

-   What happens when a pthread gets created? (you don’t need to go into super specifics)

-   Where is each thread’s stack?

-   How do you get a return value given a <span>`pthread_t`</span>? What are the ways a thread can set that return value? What happens if you discard the return value?

-   Why is <span>`pthread_join`</span> important (think stack space, registers, return values)?

-   What does <span>`pthread_exit`</span> do under normal circumstances (ie you are not the last thread)? What other functions are called when you call pthread\_exit?

-   Give me three conditions under which a multithreaded process will exit. Can you think of any more?

-   What is an embarrassingly parallel problem?
