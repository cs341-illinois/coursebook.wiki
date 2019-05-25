  - [Appendix](#appendix)
      - [Shell](#shell)
          - [Shell tricks and tips](#shell-tricks-and-tips)
          - [Alright then what’s a
            terminal?](#alright-then-whats-a-terminal)
          - [Common Utilities](#common-utilities)
          - [Syntactic](#syntactic)
          - [What are environment
            variables?](#what-are-environment-variables)
      - [Stack Smashing](#stack-smashing)
      - [System Programming Jokes](#system-programming-jokes)
          - [Light bulb jokes](#light-bulb-jokes)
          - [Groaners](#groaners)
          - [System Programmer
            (Definition)](#system-programmer-definition)


<span> </span>

<span>0pt</span><span>5.5ex plus 1ex minus .2ex</span><span>4.3ex plus
.2ex</span> <span>0pt</span><span>5.5ex plus 1ex minus
.2ex</span><span>2.3ex plus .2ex</span> <span>0pt</span><span>5.5ex plus
1ex minus .2ex</span><span>2.3ex plus .2ex</span>

# Appendix

## Shell

A shell is actually how you are going to be interacting with the system.
Before user friendly operating systems, when a computer started up all
you had access to was a shell. This meant that all of your commands and
editing had to be done this way. Nowadays, our computers start up in
desktop mode, but one can still access a shell using a terminal.

    (Stuff) $

It is ready for your next command\! You can type in a lot of Unix
utilities like `ls`, `echo Hello` and the shell will execute them and
give you the result. Some of these are what are known as
`shell-builtins` meaning that the code is in the shell program itself.
Some of these are compiled programs that you run. The shell only looks
through a special variable called path which contains a list of `:`
separated paths to search for an executable with your name, here is an
example path.

    $ echo $PATH
    /usr/local/sbin:/usr/local/bin:/usr/sbin:
    /usr/bin:/sbin:/bin:/usr/games:/usr/local/games

So when the shell executes `ls`, it looks through all of those
directories, finds `/bin/ls` and executes that.

    $ ls
    ...
    $ /bin/ls

You can always call through the full path. That is always why in past
classes if you want to run something on the terminal you’ve had to do
`./exe` because typically the directory that you are working in is not
in the `PATH` variable. The `.` expands to your current directory and
your shell executes `<current_dir>/exe` which is a valid command.

### Shell tricks and tips

  - The up arrow will get you your most recent command

  - `ctrl-r` will search commands that you previously ran

  - `ctrl-c` will interrupt your shell’s process

  - `!!` will execute the last command

  - `!<num>` goes back that many commands and runs that

  - `!<prefix>` runs the last command that has that prefix

  - `!$` is the last arg of the previous command

  - `!*` is all args of the previous command

  - `p̂atŝub` takes the last command and substitutes the pattern pat for
    the substitution sub

  - `cd -` goes to the previous directory

  - `pushd <dir>` pushes the current directory on a stack and cds

  - `popd` cds to the directory at the top of the stack

### Alright then what’s a terminal?

A terminal is just an application that displays the output form the
shell. You can have your default terminal, a quake based terminal,
terminator, the options are endless\!

### Common Utilities

1.  `cat` concatenate multiple files. It is regularly used to print out
    the contents of a file to the terminal but the original use was
    concatenation.
    
        $ cat file.txt
        ...
        $ cat shakespeare.txt shakespeare.txt > two_shakes.txt

2.  `diff` tells you the difference of the two files. If nothing is
    printed, then zero is returned meaning the files are the same byte
    for byte. Otherwise, the longest common subsequence difference is
    printed
    
        $ cat prog.txt
        hello
        world
        $ cat adele.txt
        hello
        it's me
        $ diff prog.txt prog.txt
        $ diff shakespeare.txt shakespeare.txt
        2c2
        < world
        ---
        > it's me

3.  `grep` tells you which lines in a file or standard in match a POSIX
    pattern.
    
        $ grep it adele.txt
        it's me

4.  `ls` tells you which files are in the current directory.

5.  `cd` this is a shell builtin but it changes to a relative or
    absolute directory
    
        $ cd /usr
        $ cd lib/
        $ cd -
        $ pwd
        /usr/

6.  `man` every system programmers favorite command, tells you more
    about all your favorite functions\!

7.  `make` executes programs according to a makefile.

### Syntactic

Shells have many useful utilities like saving output to a file using
redirection `>`. This overwrites the file from the beginning. If you
only meant to append to the file, you can use `>>`. Unix also allows
file descriptor swapping. This means that you can take the output going
to one file descriptor and make it seem like its coming out of another.
The most common one is `2>&1` which means take the stderr and make it
seem like it is coming out of standard out. This is important because
when you use `>` and `>>` they only write the standard output of the
file. There are some examples below.

    $ ./program > output.txt # To overwrite
    $ ./program >> output.txt # To append
    $ ./program 2>&1 > output_all.txt # stderr & stdout
    $ ./program 2>&1 > /dev/null # don't care about any output

The pipe operator has a fascinating history. The UNIX philosophy is
writing small programs and chaining them together to do new and
interesting things. Back in the early days, hard disk space was limited
and write times were slow. Brian Kernighan wanted to maintain the
philosophy while also not having to write a bunch of intermediate files
that take up hard drive space. So, the UNIX pipe was born. A pipe take
the `stdout` of the program on its left and feeds it to the `stdin` of
the program on its write. Consider the command `tee`. It can be used as
a replacement for the redirection operators because tee will both write
to a file and output to standard out. It also has the added benefit that
it doesn’t need to be the last command in the list. Meaning, that you
can write an intermediate result and continue your piping.

    $ ./program | tee output.txt # Overwrite
    $ ./program | tee -a output.txt # Append
    $ head output.txt | wc | head -n 1 # Multi pipes
    $ ((head output.txt) | wc) | head -n 1 # Same as above
    $ ./program | tee intermediate.txt | wc

The `&&` and `||` operator are operators that execute a command
sequentially. `&&` only executes a command if the previous command
succeeds, and `||` always executes the next command.

    $ false && echo "Hello!"
    $ true && echo "Hello!"
    $ false || echo "Hello!"

### What are environment variables?

Well each process gets its own dictionary of environment variables that
are copied over to the child. Meaning, if the parent changes their
environment variables it won’t be transferred to the child and vice
versa. This is important in the fork-exec-wait trilogy if you want to
exec a program with different environment variables than your parent (or
any other process).

For example, you can write a C program that loops through all of the
time zones and executes the `date` command to print out the date and
time in all locals. Environment variables are used for all sorts of
programs so modifying them is important.

## Stack Smashing

Each thread uses a stack memory. The stack ‘grows downwards’ - if a
function calls another function, then the stack is extended to smaller
memory addresses. Stack memory includes non-static automatic (temporary)
variables, parameter values and the return address. If a buffer is too
small some data (e.g. input values from the user), then there is a real
possibility that other stack variables and even the return address will
be overwritten. The precise layout of the stack’s contents and order of
the automatic variables is architecture and compiler dependent. However
with a little investigative work we can learn how to deliberately smash
the stack for a particular architecture.

The example below demonstrates how the return address is stored on the
stack. For a particular 32 bit architecture
<a href="http://cs-education.github.io/sys/">http://cs-education.github.io/sys/</a>,
we determine that the return address is stored at an address two
pointers (8 bytes) above the address of the automatic variable. The code
deliberately changes the stack value so that when the input function
returns, rather than continuing on inside the main method, it jumps to
the exploit function instead.

``` c
// Overwrites the return address on the following machine:
// http://cs-education.github.io/sys/
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

void breakout() {
    puts("Welcome. Have a shell...");
    system("/bin/sh");
}
void input() {
  void *p;
  printf("Address of stack variable: %p\n", &p);
  printf("Something that looks like a return address on stack: %p\n", *((&p)+2));
  // Let's change it to point to the start of our sneaky function.
  *((&p)+2) = breakout;
}
int main() {
    printf("main() code starts at %p\n",main);

    input();
    while (1) {
        puts("Hello");
        sleep(1);
    }

    return 0;
}
```

There are
<a href="https://en.wikipedia.org/wiki/Stack_buffer_overflow">https://en.wikipedia.org/wiki/Stack_buffer_overflow</a>
of ways that computers tend to get around this.

## System Programming Jokes

`0x43 0x61 0x74 0xe0 0xf9 0xbf 0x5f 0xff 0x7f 0x00`

Warning: Authors are not responsible for any neuro-apoptosis caused by
these “jokes.” - Groaners are allowed.

### Light bulb jokes

Q. How many system programmers does it take to change a lightbulb?

A. Just one but they keep changing it until it returns zero.

A. None they prefer an empty socket.

A. Well you start with one but actually it waits for a child to do all
of the work.

### Groaners

Why did the baby system programmer like their new colorful blankie? It
was multithreaded.

Why are your programs so fine and soft? I only use 400-thread-count or
higher programs.

Where do bad student shell processes go when they die? Forking Hell.

Why are C programmers so messy? They store everything in one big heap.

### System Programmer (Definition)

A system programmer is…

Someone who knows `sleepsort` is a bad idea but still dreams of an
excuse to use it.

Someone who never lets their code deadlock… but when it does, causes
more problems than everyone else combined.

Someone who believes zombies are real.

Someone who doesn’t trust their process to run correctly without testing
with the same data, kernel, compiler, RAM, filesystem size,file system
format, disk brand, core count, CPU load, weather, magnetic flux,
orientation, pixie dust, horoscope sign, wall color, wall gloss and
reflectance, motherboard, vibration, illumination, backup battery, time
of day, temperature, humidity, lunar position, sun-moon, co-position…

A system program …

Evolves until it can send email.

Evolves until it has the potential to create, connect and kill other
programs and consume all possible CPU,memory,network,… resources on all
possible devices but chooses not to. Today.
