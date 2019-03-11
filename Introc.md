-   [C Programming Language](#c-programming-language)
    -   [History of C](#history-of-c)
    -   [Features](#features)
    -   [Crash course intro to C](#crash-course-intro-to-c)
    -   [Preprocessor](#preprocessor)
        -   [Extra: Includes and conditionals](#extra-includes-and-conditionals)
    -   [Language Facilities](#language-facilities)
        -   [Keywords](#keywords)
        -   [C data types](#c-data-types)
        -   [Operators](#operators)
    -   [Common C Functions](#common-c-functions)
        -   [Input/Output](#inputoutput)
        -   [string.h](#string.h)
        -   [Conventions/Errno](#conventionserrno)
    -   [System Calls](#system-calls)
    -   [C Memory Model](#c-memory-model)
        -   [Structs](#structs)
        -   [Strings in C](#strings-in-c)
        -   [Two places for strings](#two-places-for-strings)
    -   [Pointers](#pointers)
        -   [Pointer Basics](#pointer-basics)
        -   [Pointer Arithmetic](#pointer-arithmetic)
        -   [What is a void pointer?](#what-is-a-void-pointer)
    -   [Shell](#shell)
    -   [Common Bugs](#common-bugs)
        -   [Double Frees](#double-frees)
        -   [Returning pointers to automatic variables](#returning-pointers-to-automatic-variables)
        -   [Buffer overflow/ underflow](#buffer-overflow-underflow)
        -   [Using uninitialized variables](#using-uninitialized-variables)
        -   [Assuming Uninitialized memory will be zeroed](#assuming-uninitialized-memory-will-be-zeroed)
    -   [Logic and Program flow mistakes](#logic-and-program-flow-mistakes)
        -   [Equal vs. equality](#equal-vs.equality)
        -   [Undeclared or incorrectly prototyped functions](#undeclared-or-incorrectly-prototyped-functions)
        -   [Extra Semicolons](#extra-semicolons)
    -   [Topics](#topics)
    -   [Questions/Exercises](#questionsexercises)
    -   [Rapid Fire: Pointer Arithmetic](#rapid-fire-pointer-arithmetic)
        -   [Rapid Fire Solutions](#rapid-fire-solutions)

\[1\]\[\] <span> </span>

C Programming Language
======================

<span>**If you want to teach systems, don’t drum up the programmers, sort the issues, and make PRs. Instead, teach them to yearn for the vast and endless C.** - **Antoine de Saint-Exupéry (With edits from Bhuvy)**</span>

<span>C</span> is the de-facto programming language to do serious system serious programming. Why? Most kernels are written in largely in C. The <span>linux kernel</span> and the XNU kernel of which Mac OS X is based off. The Windows Kernel uses C++, but doing system programming on that is much harder on windows that UNIX for beginner system programmers. Most of you have some experience with C++, but C is a different beast entirely. You don’t have nice abstractions like classes and RAII to clean up memory. You are going to have to do that yourself. C gives you much more of an opportunity to shoot yourself in the foot but lets you do thinks at a much finer grain level.

History of C
------------

C was developed by Dennis Ritchie and Ken Thompson at Bell Labs back in 1973 . Back then, we had gems of programming languages like Fortran, ALGOL, and LISP. The goal of C was two fold. One, to target the most popular computers at the time liek the PDP-7. Two, try and remove some of the lower level constructs like managing registers, programming assembly for jumps and instead create a language that had the power to express programs procedurally (as opposed to mathematically like lisp) with more readable code all while still having the ability to interface with the operating system. It sounded like a tough feat. At first, it was only used internally at Bell Labs along with the UNIX operating system.

The first “real” standardization is with Brian Kerninghan and Dennis Ritchies book . It is still widely regarded today as the only <span>portable</span> set of C instructions. The K&R book is known as the de-facto standard for learning C. There were different standards of C from ANSI to ISO after the Unix guides. The one that we will be mainly focusing on is the <span>POSIX</span> C library. Now to get the elephant out of the room, the Linux kernel is not entirely POSIX compliant. Mostly, it is because they didn’t want to pay the fee for compliance but also it doesn’t want to be completely compliant with a bunch of different standards because then it has to ensue increasing development costs to maintain compliance.

Fast forward however many years, and we are at the current C standard put forth by ISO: C11. Not all the code that we us in this class will be in this format. We will aim to using C99 as the standard that most computers recognize. We will talk about some off-hand features like <span>`getline`</span> because they are so widely used with the GNU-C library. We’ll begin by providing a decently comprehensive overview of the language with pairing facilities.

Features
--------

-   Fast. There is nothing separating you and the system.

-   Simple. C and its standard library pose a simple set of portable functions.

-   Memory Management. C let’s you manage your memory. This can also bite you if you have memory errors.

-   It’s Everywhere. Pretty much every computer that is not embedded has some way of interfacing with C. The standard library is also everywhere. C has stood the test of time as a popular language, and it doesn’t look like it is going anywhere.

Crash course intro to C
-----------------------

The only way to start learning C is by starting with hello world. As per the original example that Kernighan and Ritchie proposed way back when, the hello world hasn’t changed that much.

``` c
#include <stdio.h>
int main(void) { 
    printf("Hello World\n");
    return 0; 
}
```

1.  The <span>`#include`</span> directive takes the file <span>`stdio.h`</span> (which stands for **st**an**d**ard **i**nput and **o**utput) located somewhere in your operating system, copies the text, and substitutes it where the <span>`#include`</span> was.

2.  The <span>`int main(void)`</span> is a function declaration. The first word <span>`int`</span> tells the compiler what the return type of the function is. The part before the parens (<span>`main`</span>) is the function name. In C, no two functions can have the same name in a single compiled program, shared libraries are a different touchy subject. Then, what comes after is the paramater list. When we give the parameter list for regular functions <span>`(void)`</span> that means that the compiler should error if the function is called with any arguments. For regular functions having a declaration like <span>`void func()`</span> means that you are allowed to call the function like <span>`func(1, 2, 3)`</span> because there is no delimiter . In the case of <span>`main`</span>, it is a special function. There are many ways of declaring <span>`main`</span> but the ones that you will be familiar with are <span>`int main(void)`</span>, <span>`int main()`</span>, and <span>`int main(int argc, char *argv[])`</span>.

3.  <span>`printf(Hello World);`</span> is what we call a function call. <span>`printf`</span> is defined as a part of <span>`stdio.h`</span>. The function has been compiled and lives somewhere else on our machine. All we need to do is include the header and call the function with the appropriate parameters (a string literal <span>`Hello World`</span>). If you don’t have the newline, the buffer will not be flushed. It is by convention that buffered IO is not flushed until a newline.

4.  <span>`return 0;`</span>. <span>`main`</span> has to return an integer. By convention, <span>`return 0`</span> means success and anything else means failure .

<!-- -->

    $ gcc main.c -o main
    $ ./main
    Hello World
    $

1.  <span>`gcc`</span> is short for the GNU-Compiler-Collection which has a host of compilers ready for use. The compiler infers from the extension that you are trying to compile a .c file

2.  <span>`./main`</span> tells your shell to execute the program in the current directory called main. The program then prints out hello world

Preprocessor
------------

What is the preprocessor? Preprocessing is an operation that the compiler performs **before** actually compiling the program. It is a copy and paste command. Meaning the following susbtitution is performed.

``` c
#define MAX_LENGTH 10
char buffer[MAX_LENGTH]
// After
char buffer[10]
```

There are side effects to the preprocessor though. One problem is that the preprocessor needs to be able to tokenize properly, meaning trying to redefine the interals of the C language with a preprocessor may be impossible. Another problem is that they can’t be nested infinitely – there is an unbounded depth where they need to stop. Macros are also just simple text substitutions.

``` c
#define min(a,b) ((a)<(b) ? (a) : (b))
int x = 4;
if(min(x++, 5)) printf("%d is six", x);
```

Macros are simple text substitution so the above example expands to <span>`x++ < 100 ? x++ : 100`</span> (parenthesis omitted for clarity). Now for this case, it is opaque what gets printed out but it will be 6. Also consider the edge case when operator precedence comes into play.

``` c
#define min(a,b) a < b ? a : b
int x = 99;
int r = 10 + min(99, 100); // r is 100!
// This is what it is expanded to
int r = 10 + 99 < 100 ? 99 : 100
// Which means
int r = (10 + 99) < 100 ? 99 : 100
```

You can also have logical problems with the flexibility of certain parameters. One common source of confusion is with static arrays and the <span>`sizeof`</span> operator.

``` c
#define ARRAY_LENGTH(A) (sizeof((A)) / sizeof((A)[0]))
int static_array[10]; // ARRAY_LENGTH(static_array) = 10
int* dynamic_array = malloc(10); // ARRAY_LENGTH(dynamic_array) = 2 or 1
```

What is wrong with the macro? Well, it works if we have a static array like the first array because <span>`sizeof`</span> a static array returns the number of bytes that array takes up, and dividing it by the <span>`sizeof(an_element)`</span> would give you the number of entries. But if we use a pointer to a piece of memory, taking the sizeof the pointer and dividing it by the size of the first entry won’t always give us the size of the array.

### Extra: Includes and conditionals

The other preprocessor include is the <span>`#include`</span> directive and conditionals. The include directive is explained by example.

``` c
// foo.h
int bar();
```

``` c
// foo.c unpreprocessed
#include "foo.h"
int bar() {
}
```

After preprocessing, the compiler sees this

``` c
// foo.c unpreprocessed
int bar();

int bar() {

}
```

The other thing we have is conditionals. If a macro is defined or equal to zeros, that branch is not taken

``` c
int main() {
#ifdef __GNUC__
    return 1;
#else
    return 0;
#endif
}
```

Using <span>`gcc`</span> your compiler would see this

``` c
int main() {
    return 1;
}
```

Using <span>`clang`</span> your compiler would see this

``` c
int main() {
    return 0;
}
```

Language Facilities
-------------------

### Keywords

C has an assortment of keywords. Here are some constructs that you should know briefly as of C99.

1.  <span>`break`</span> is a keyword that is used in case statements or looping statements. When used in a case statement, the program jumps to the end of the block.

    ``` c
    switch(1) {
      case 1: /* Goes to this switch */
        puts("1");
        break; /* Jumps to the end of the block */
      case 2: /* Ignores this program */
        puts("2");
        break;
    } /* Continues here */
    ```

    In the context of a loop, it breaks out of the inner-most loop. The loop can be either a <span>`for`</span>, <span>`while`</span>, or <span>`do-while`</span> construct

    ``` c
    while(1) {
      while(2) {
        break; /* Breaks out of while(2) */
      } /* Jumps here */
      break; /* Breaks out of while(1) */
    } /* Continues here */
    ```

2.  <span>`const`</span> is a language level construct that tells the compiler that this data should not be modified. If one tries to change a const variable, the program will not even compile. <span>`const`</span> works a little differently when put before the type, the compiler flips the first type and const. Then the compiler uses a left associativity rule. Meaning that whatever is left of the pointer is constant. This is known as const-correctedness.

    ``` c
    const int i = 0; // Same as "int const i = 0"
    char *str = ...; // Mutable pointer to a mutable string
    const char *const_str = ...; // Mutable pointer to a constant string
    char const *const_str2 = ...; // Same as above
    const char *const const_ptr_str = ...;
    // Constant pointer to a constant string
    ```

    But, it is important to know that this is a compiler imposed restriction only. There are ways of getting around this and the program will run fine with defined behavior. In systems programming, the only type of memory that you can’t write to is system write-protected memory.

    ``` c
    const int i = 0; // Same as "int const i = 0"
    (*((int *)&i)) = 1; // i == 1 now
    const char *ptr = "hi";
    *ptr = '\0'; // Will cause a Segmentation Violation
    ```

3.  <span>`continue`</span> is a control flow statement that exists only in loop constructions. Continue will skip the rest of the loop body and set the program counter back to the start of the loop before.

    ``` c
    int i = 10;
    while(i--) {
      if(1) continue; /* This gets triggered */
      *((int *)NULL) = 0;
    } /* Then reaches the end of the while loop */
    ```

4.  <span>`do {} while();`</span> is another loop constructs. These loops execute the body and then check the condition at the bottom of the loop. If the condition is zero, the loop body is not executed and the rest of the program is executed. Otherwise, the loop body is executed.

    ``` c
    int i = 1;
    do {
      printf("%d\n", i--);
    } while (i > 10) /* Only executed once */
    ```

5.  <span>`enum`</span> is to declare an enumeration. An enumeration is a type that can take on many, finite values. If you have an enum and don’t specify any numerics, the c compiler when generate a unique number for that enum (within the context of the current enum) and use that for comparisons. To declare an instance of an enum, you must say <span>`enum <type> varname`</span>. The added benefit to this is that C can type check these expressions to make sure that you are only comparing alike types.

    ``` c
    enum day{ monday, tuesday, wednesday,
      thursday, friday, saturday, sunday};

    void process_day(enum day foo) {
      switch(foo) {
        case monday:
          printf("Go home!\n"); break;
        // ...
      }
    }
    ```

    It is completely possible to assign enum values to either be different or the same. Just don’t rely on the compiler for consistent numbering. If you are going to use this abstraction, try not to break it.

    ``` c
    enum day{ 
      monday = 0, 
      tuesday = 0, 
      wednesday = 0,
      thursday = 1, 
      friday = 10, 
      saturday = 10, 
      sunday = 0};

    void process_day(enum day foo) {
      switch(foo) {
        case monday:
          printf("Go home!\n"); break;
        // ...
      }
    }
    ```

6.  <span>`extern`</span> is a special keyword that tells the compiler that the variable may be defined in another object file or a library, so the compiler doesn’t throw an error when either the variable is not defined or if the variable is defined twice because the first file will really be referencing the variable in the other file.

    ``` c
    // file1.c
    extern int panic;

    void foo() {
      if (panic) {
        printf("NONONONONO");
      } else {
        printf("This is fine");
      }
    }

    //file2.c

    int panic = 1;
    ```

7.  <span>`for`</span> is a keyword that allows you to iterate with an initialization condition, a loop invariant, and an update condition. This is meant to be a replacement for the while loop

    ``` c
    for (initialization; check; update) {
      //...
    }

    // Typically
    int i;
    for (i = 0; i < 10; i++) {
      //...
    }
    ```

    One thing to note is that as of the C89 standard, you cannot declare variables inside the <span>`for`</span> loop. This is because there was a disagreement in the standard for how the scoping rules of a variable defined in the loop would work. It has since been resolved with more recent standards, so people can use the for loop that they know and love today

    ``` c
    for(int i = 0; i < 10; ++i) {
      
    }
    ```

    The order of evaluation for a <span>`for`</span> loop is as follows

    1.  Perform the initialization condition.

    2.  Check the invariant. If false, terminate the loop and execute the next statement. If true, continue to the body of the loop.

    3.  Perform the body of the loop.

    4.  Perform the update condition.

    5.  Jump to (2).

8.  <span>`goto`</span> is a keyword that allows you to do conditional jumps. Do not use <span>`goto`</span> in your programs. The reason being is that it makes your code infinitely more hard to understand when strung together with multiple chains. It is fine to use in some contexts though. The keyword is usually used in kernel contexts when adding another stack frame for cleanup isn’t a good idea. The canonical example of kernel cleanup is as below.

    ``` c
    void setup(void) {
      Doe *deer;
      Ray *drop;
      Mi *myself;

      if (!setupdoe(deer)) {
        goto finish;
      } 

      if (!setupray(drop)) {
        goto cleanupdoe;
      } 

      if (!setupmi(myself)) {
        goto cleanupray;
      }

      perform_action(deer, drop, myself);

    cleanupray:
      cleanup(drop);
    cleanupdoe:
      cleanup(deer);
    finish:
      return;
    } 
    ```

9.  <span>`if else else-if`</span> are control flow keywords. There are a few ways to use these (1) A bare if (2) An if with an else (3) an if with an else-if (4) an if with an else if and else. The statements are always executed from the if to the else. If any of the intermediate conditions are true, the if block performs that action and goes to the end of that block.

    ``` c
    // (1)

    if (connect(...))
      return -1;

    // (2)
    if (connect(...)) {
      exit(-1);
    } else {
      printf("Connected!");
    }

    // (3)
    if (connect(...)) {
      exit(-1);
    } else if (bind(..)) {
      exit(-2);
    }

    // (1)
    if (connect(...)) {
      exit(-1);
    } else if (bind(..)) {
      exit(-2);
    } else {
      printf("Successfully bound!");
    }
    ```

10. <span>`inline`</span> is a compiler keyword that tells the compiler it’s okay not to create a new function in the assembly. Instead, the compile is hinted at substituting the function body directly into the calling function. This is not always recommended explicitly as the compiler is usually smart enough to know when to <span>`inline`</span> a function for you.

    ``` c
    inline int max(int a, int b) {
      return a < b ? a : b;
    }

    int main() {
      printf("Max %d", max(a, b));
      // printf("Max %d", a < b ? a : b);
    }
    ```

11. <span>`restrict`</span> is a keyword that tells the compiler that this particular memory region shouldn’t overlap with all other memory regions. The use case for this is to tell users of the program that it is undefined behavior if the memory regions overlap.

    ``` c
    memcpy(void * restrict dest, const void* restrict src, size_t bytes);

    void add_array(int *a, int * restrict c) {
      *a += *c;
    }
    int *a = malloc(3*sizeof(*a));
    *a = 1; *a = 2; *a = 3;
    add_array(a + 1, a) // Well defined
    add_array(a, a) // Undefined
    ```

12. <span>`return`</span> is a control flow operator that exits the current function. If the function is <span>`void`</span> then it simply exits the functions. Otherwise another parameter follows as the return value.

    ``` c
    void process() {
      if (connect(...)) {
        return -1;
      } else if (bind(...)) {
        return -2
      }
      return 0;
    }
    ```

13. <span>`signed`</span> is a modifier which is rarely used, but it forces an type to be signed instead of unsigned. The reasont that this is so rarely used is because types are signed by default and need to have the <span>`unsigned`</span> modifier to make them unsigned but it may be useful in cases where you want the compiler to default a signed type like.

    ``` c
    int count_bits_and_sign(signed representation) {
      //...
    }
    ```

14. <span>`sizeof`</span> is an operator that is evaluated at compile time, which evaluates to the number of bytes that the expression contains. Meaning that when the compiler infers the type the following code changes.

    ``` c
    char a = 0;
    printf("%zu", sizeof(a++));
    ```

    ``` c
    char a = 0;
    printf("%zu", 1);
    ```

    Which then the compiler is allowed to operate on further. A note that you must have a complete definition of the type at compile time or else you may get an odd error. Consider the following

    ``` c
    // file.c
    struct person;

    printf("%zu", sizeof(person));

    // file2.c

    struct person {
      // Declarations
    }
    ```

    This code will not compile because sizeof is not able to compile <span>`file.c`</span> without knowing the full declaration of the `person` struct. That is typically why we either put the full declaration in a header file or we abstract the creation and the interaction away so that users cannot access the internals of our struct. Also, if the compiler knows the full length of an array object, it will use that in the expression instead of decaying it to a pointer.

    ``` c
    char str1[] = "will be 11";
    char* str2 = "will be 8";
    sizeof(str1) //11 because it is an array
    sizeof(str2) //8 because it is a pointer
    ```

    Be careful, using sizeof for the length of a string!

15. <span>`static`</span> is a type specifier with three meanings.

    1.  When used with a global variable or function declaration it means that the scope of the variable or the function is only limited to the file.

    2.  When used with a function variable, that declares that the variable has static allocation – meaning that the variable is allocated once at program start up not every time the program is run.

    ``` c
    static int i = 0;

    static int _perform_calculation(void) {
      // ...
    }

    char *print_time(void) {
      static char buffer[200]; // Shared every time a function is called
      // ...
    }
    ```

16. <span>`struct`</span> is a keyword that allows you to pair multiple types together into a new structure. Structs are contiguous regions of memory that one can access specific elements of each memory as if they were separate variables.

    ``` c
    struct hostname {
      const char *port;
      const char *name;
      const char *resource;
    }; // You need the semicolon at the end
    // Assign each individually
    struct hostname facebook;
    facebook.port = "80";
    facebook.name = "www.google.com";
    facebook.resource = "/";

    // You can use static initialization in later versions of c
    struct hostname google = {"80", "www.google.com", "/"};
    ```

17. <span>`switch case default`</span> Switches are essentially glorified jump statements. Meaning that you take either a byte or an integer and the control flow of the program jumps to that location.

    ``` c
    switch(/* char or int */) {
      case INT1: puts("1");
      case INT2: puts("2");
      case INT3: puts("3");
    }
    ```

    If we give a value of 2 then

    ``` c
    switch(2) {
      case 1: puts("1"); /* Doesn't run this */
      case 2: puts("2"); /* Runs this */
      case 3: puts("3"); /* Also runs this */
    }
    ```

18. <span>`typedef`</span> declares an alias for a type. Often used with structs to reduce the visual clutter of having to write ‘struct’ as part of the type.

    ``` c
    typedef float real; 
    real gravity = 10;
    // Also typedef gives us an abstraction over the underlying type used. 
    // In the future, we only need to change this typedef if we
    // wanted our physics library to use doubles instead of floats.

    typedef struct link link_t; 
    //With structs, include the keyword 'struct' as part of the original types
    ```

    In this class, we regularly typedef functions. A typedef for a function can be this for example

    ``` c
    typedef int (*comparator)(void*,void*);

    int greater_than(void* a, void* b){
        return a > b;
    }
    comparator gt = greater_than;
    ```

    This declares a function type comparator that accepts two <span>`void*`</span> params and returns an integer.

19. <span>`union`</span> is a new type specifier. A union is one piece of memory that a bunch of variables occupy. It is used to maintain consistency while having the flexibility to switch between types without mainting functions to keep track of the bits. Consider an example where we have different pixel values.

    ``` c
    union pixel {
      struct values {
        char red;
        char blue;
        char green;
        char alpha;
      } values;
      uint32_t encoded;
    }; // Ending semicolon needed
    union pixel a;
    // When modifying or reading
    a.values.red;
    a.values.blue = 0x0;

    // When writing to a file
    fprintf(picture, "%d", a.encoded);
    ```

20. <span>`unsigned`</span> is a type modifier that forces <span>`unsigned`</span> behavior in the variables they modify. Unsigned can only be on primitive int types (like <span>`int`</span> and <span>`long`</span>). There is a lot of behavior associated with unsigned arthmetic and whatnot, just know for the most part unless you need to do bit shifting you probably won’t need it.

21. <span>`void`</span> is a two folded keyword. When used in terms of function or parameter definition then it means that it returns no value or accepts no parameter specifically. The following declares a function that accepts no parameters and returns nothing.

    ``` c
    void foo(void);
    ```

    The other use of <span>`void`</span> is when you are defining. A <span>`void *`</span> pointer is just a memory address. It is specified as an incomplete type meaning that you cannot dereference it but it can be promoted to any time to any other type. Pointer arithmetic with these pointer is undefined behavior.

    ```
    int *array = void_ptr; // No cast needed
    ```

22. <span>`volatile`</span> is a compiler keyword. This means that the compiler should not optimize its value out. Consider the following simple function.

    ``` c
    int flag = 1;
    pass_flag(&flag);
    while(flag) {
        // Do things unrelated to flag
    }
    ```

    The compiler may, since the internals of the while loop have nothing to do with the flag, optimize it to the following even though a function may alter the data.

    ``` c
    while(1) {
        // Do things unrelated to flag
    }
    ```

    If you put the volatile keyword then it forces the compiler to keep the variable in and perform that check. This is particularly useful for cases where you are doing multi-process or multi-threading programs so that we can

23. <span>`while `</span> represents the traditional <span>`while`</span> loop. There is a condition at the top of the loop. While that condition evaluates to a non-zero value, the loop body will be run.

### C data types

1.  <span>`char`</span> Represents exactly one byte of data. The number of bits in a byte might vary. <span>`unsigned char`</span> and <span>`signed char`</span> mean the exact same thing. This must be aligned on a boundary (meaning you cannot use bits in between two addresses). The rest of the types will assume 8 bits in a byte.

2.  <span>`short (short int)`</span> must be at least two bytes. This is aligned on a two byte boundary, meaning that the address must be divisble by two.

3.  <span>`int`</span> must be at least two bytes. Again aligned to a two byte boundary . On most machines this will be 4 bytes.

4.  <span>`long (long int)`</span> must be at least four bytes, which are aligned to a four byte boundary. On some machines this can be 8 bytes.

5.  <span>`long long`</span> must be at least eight bytes, aligned to an eight byte boundary.

6.  <span>`float`</span> represents an IEEE-754 single percision floating point number tightly specified by IEEE . This will be four bytes aligned to a four byte boundary on most machines.

7.  <span>`double`</span> represents an IEEE-754 double percision floating point number specified by the same standard, which is aligned to the nearest eight byte boundary.

### Operators

Operators are language constructs in C that are defined as part of the grammar of the language.

1.  <span>`[]`</span> is the subscript operator. `a[n] == (a + n)*` where `n` is a number type and `a` is a pointer type.

2.  <span>`->`</span> is the structure dereference operator. If you have a pointer to a struct `*p`, you can use this to access one of its elements. `p->element`.

3.  <span>`.`</span> is the structure reference operator. If you have an object on the stack `a` then you can access an element `a.element`.

4.  <span>`+/-a`</span> is the unary plus and minus operator. They either keep or negate the sign, respectively, of the integer or float type underneath.

5.  <span>`*a`</span> is the dereference operator. If you have a pointer `*p`, you can use this to access the element located at this memory address. If you are reading, the return value will be the size of the underlying type. If you are writing, the value will be written with an offset.

6.  <span>`&a`</span> is the addressof operator. This takes the an element and returns its address.

7.  <span>`++`</span> is the increment operator. You can either take it prefix or postfix, meaning that the variable that is being incremented can either be before or after the operator. <span>`a = 0; ++a === 1`</span> and <span>`a = 1; a++ === 0`</span>.

8.  <span>`–`</span> is the decrement operator. Same semantics as the increment operator except with decreasing the value by one.

9.  <span>`sizeof`</span> is the sizeof operator. This is also mentioned in the keywords section.

10. <span>`a <mop> b`</span> where <span>``&lt;mop&gt;=+, -, \*, %, /</span> are the mathematical binary operators. If the operands are both number types, then the operations are plus, minus, times, modulo, and division respectively. If the left operand is a pointer and the right operand is an integer type, then only plus or minux may be used and the rules for pointer arithmetic are invoked.

11. <span>`>>/<<`</span> are the bit shift operators. The operand on the right has to be an integer type whose signedness is ignored unless it is signed negative in which case the behavior is undefined. The operator on the left decides a lot of semantics. If we are left shifting, there will always be zeros introduced on the right. If we are right shifting there are a few different cases

    -   If the operand on the left is signed, then the integer is sign extended. This means that if the number has the sign bit set, then any shift right will introduce ones on the left. If the number does not have the sign bit set, any shift right will introduce zeros on the left.

    -   If the operand is unsigned, zeros will be introduced on the left either way.

    ``` c
    unsigned short uns = -127; // 1111111110000001
    short sig = 1; // 0000000000000001
    uns << 2; // 1111111000000100
    sig << 2; // 0000000000000100
    uns >> 2; // 1111111111100000
    sig >> 2; // 0000000000000000
    ```

12. <span>`<=/>=`</span> are the greater than equal to/less than equal to operators. They do as the name implies.

13. <span>`</>`</span> are the greater than/less than operators. They again do as the name implies.

14. <span>`==/=`</span> are the equal/not equal to operators. They once again do as the name implies.

15. <span>`&&`</span> is the logical and operator. If the first operand is zero, the second won’t be evaluated and the expression will evaluate to 0. Otherwise, it yields a 1-0 value of the second operand.

16. <span>`||`</span> is the logical or operator. If the first operand is not zero, then second won’t be evaluated and the expression will evaluate to 1. Otherwise, it yields a 1-0 value of the second operand.

17. <span>`!`</span> is the logical not operator. If the operand is zero, then this will return 1. Otherwise, it will return 0.

18. <span>`&`</span> If a bit is set in both operands, it is set in the output. Otherwise, it is not.

19. <span>`|`</span> If a bit is set in either operand, it is set in the output. Otherwise, it is not.

20. <span>`~`</span> If a bit is set in the input, it will not be set in the output and vice versa.

21. <span>`?:`</span> is the tertinary operator. You put a boolean condition before the and if it evaluates to non-zero the element before the colon is returned otherwise the element after is. <span>`1 ? a : b === a`</span> and <span>`0 ? a : b === b`</span>.

22. <span>`a, b`</span> is the comma operator. <span>`a`</span> is evaluated and then <span>`b`</span> is evaluated and <span>`b`</span> is returned.

Common C Functions
------------------

To find more information about any functions, use the man pages. Note the man pages are organized into sections. Section 2 are System calls. Section 3 are C libraries. On the web, Google <span>`man 7 open`</span>. In the shell, <span>`man -S2 open`</span> or <span>`man -S3 printf`</span>

### Input/Output

<span>`printf`</span> is the function with which most people are familiar. The first parameter is a format string that includes placeholders for the data to be printed. Common format specifiers are <span>``%s</span> treat the argument as a c string pointer, keep printing all characters until the NULL-character is reached; <span>``%d</span> print the argument as an integer; <span>``%p</span> print the argument as a memory address. By default, for performance, <span>`printf`</span> does not actually write anything out until its buffer is full or a newline is printed.

``` c
char *name = ... ; int score = ...;
printf("Hello %s, your result is %d\n", name, score);
printf("Debug: The string and int are stored at: %p and %p\n", name, &score );
// name already is a char pointer and points to the start of the array. 
// We need "&" to get the address of the int variable
```

<span>`printf`</span> calls the system call <span>`write`</span>. <span>`printf`</span> includes an internal buffer so, to increase performance <span>`printf`</span> may not call <span>`write`</span> everytime you call <span>`printf`</span>. <span>`printf`</span> is a C library function. <span>`write`</span> is a system call and as we know system calls are expensive. On the other hand, <span>`printf`</span> uses a buffer which suits our needs better at that point

To print strings and single characters use <span>`puts( name )`</span> and <span>`putchar( c )`</span> where name is a pointer to a C string and c is just a <span>`char`</span>

``` c
puts("Current selection: ");
putchar('1');
```

To print to other file streams use <span>``fprintf( \_file\_ , “Hello %s, score: %d”, name, score);</span> Where \_file\_ is either predefined ‘stdout’ ‘stderr’ or a FILE pointer that was returned by <span>`fopen`</span> or <span>`fdopen`</span>. You can also use file descriptors in the printf family of functions! Just use <span>`dprintf(int fd, char* format_string, ...);`</span> Just remember the stream may be buffered, so you will need to assure that the data is written to the file descriptor.

To print data into a C string, use <span>`sprintf`</span> or better <span>`snprintf`</span>. <span>`snprintf`</span> returns the number of characters written excluding the terminating byte. In the above example, this would be a maximum of 199. We would use <span>`sprintf`</span> in cases where we know that the size of the string will not be anything more than a certain fixed amount (think about printing an integer, it will never be more than 11 characters with the null byte)

``` c
// Fixed
char int_string[20];
sprintf(int_string, "%d", integer);

// Variable length
char result[200];
int len = snprintf(result, sizeof(result), "%s:%d", name, score);
```

If I want to <span>`printf`</span> to call write without a newline <span>`fflush( FILE* inp )`</span>. The contents of the file will be written. If I wanted to write “Hello World” with no newline, I could write it like this.

``` c
int main(){
    fprintf(stdout, "Hello World");
    fflush(stdout);
    return 0;
}
```

In addition to the printf family, there is <span>`gets`</span>. <span>`gets`</span> is deprecated in C99 standard and has been removed from the latest C standard (C11). Programs should use <span>`fgets`</span> or <span>`getline`</span> instead.

``` c
char *fgets (char *str, int num, FILE *stream); 

ssize_t getline(char **lineptr, size_t *n, FILE *stream);

// Example, the following will not read more than 9 chars
char buffer[10];
char *result = fgets(buffer, sizeof(buffer), stdin);
```

The result is NULL if there was an error or the end of the file is reached. Note, unlike <span>`gets`</span>, <span>`fgets`</span> copies the newline into the buffer, which you may want to discard. On the other hand, one of the advantages of <span>`getline`</span> is that will automatically (re-) allocate a buffer on the heap of sufficient size.

``` c
// ssize_t getline(char **lineptr, size_t *n, FILE *stream);

 /* set buffer and size to 0; they will be changed by getline */
char *buffer = NULL;
size_t size = 0;

ssize_t chars = getline(&buffer, &size, stdin);

// Discard newline character if it is present,
if (chars > 0 && buffer[chars-1] == '\n') 
    buffer[chars-1] = '\0';

// Read another line.
// The existing buffer will be re-used, or, if necessary,
// It will be `free`'d and a new larger buffer will `malloc`'d
chars = getline(&buffer, &size, stdin);

// Later... don't forget to free the buffer!
free(buffer);
```

In addition to those functions, we have <span>`perror`</span> that has a two-fold meaning. Let’s say that you have a function call that just failed because you checked the man page and it is a failing return code.<span>`perror(const char* message)`</span> will print the English version of the error to stderr.

``` c
int main(){
    int ret = open("IDoNotExist.txt", O_RDONLY);
    if(ret < 0){
        perror("Opening IDoNotExist:");
    }
    //...
    return 0;
}
```

To have a library function parse input, use <span>`scanf`</span> (or <span>`fscanf`</span> or <span>`sscanf`</span>) to get input from the default input stream, an arbitrary file stream or a C string respectively. It’s a good idea to check the return value to see how many items were parsed. <span>`scanf`</span> functions require valid pointers. It’s a common source of error to pass in an incorrect pointer value. For example,

``` c
int *data = (int *) malloc(sizeof(int));
char *line = "v 10";
char type;
// Good practice: Check scanf parsed the line and read two values:
int ok = 2 == sscanf(line, "%c %d", &type, &data); // pointer error
```

We wanted to write the character value into c and the integer value into the malloc’d memory. However, we passed the address of the data pointer, not what the pointer is pointing to! So <span>`sscanf`</span> will change the pointer itself. i.e. the pointer will now point to address 10 so this code will later fail e.g. when free(data) is called.

Now, scanf will just keep reading characters until the string ends. To stop scanf from causing a buffer overflow, use a format specifier. Make sure to pass one less than the size of the buffer.

``` c
char buffer[10];
scanf("%9s", buffer); // reads up to 9 charactes from input (leave room for the 10th byte to be the terminating byte)
```

### string.h

[More information about all of these functions](https://linux.die.net/man/3/string). Any behavior not in the docs like passing <span>`strlen(NULL)`</span> is considered undefined behavior.

-   <span>`int strlen(const char *s)`</span> returns the length of the string not including the null byte

-   <span>`int strcmp(const char *s1, const char *s2)`</span> returns an integer determining the lexicographic order of the strings. If s1 where to come before s2 in a dictionary, then a -1 is returned. If the two strings are equal, then 0. Else, 1.

-   <span>`char *strcpy(char *dest, const char *src)`</span> Copies the string at <span>`src`</span> to <span>`dest`</span>. **assumes dest has enough space for src**

-   <span>`char *strcat(char *dest, const char *src)`</span> Concatenates the string at <span>`src`</span> to the end of destination. **This function assumes that there is enough space for <span>`src`</span> at the end of destination including the NULL byte**

-   <span>`char *strdup(const char *dest)`</span> Returns a <span>`malloc`</span>’ed copy of the string.

-   <span>`char *strchr(const char *haystack, int needle)`</span> Returns a pointer to the first occurrence of <span>`needle`</span> in the <span>`haystack`</span>. If none found, <span>`NULL`</span> is returned.

-   <span>`char *strstr(const char *haystack, const char *needle)`</span> Same as above but this time a string!

-   <span>`char *strtock(const char *str, const char *delims)`</span>

    A dangerous but useful function strtok takes a string and tokenizes it. Meaning that it will transform the strings into separate strings. This function has a lot of specs so please read the man pages a contrived example is below.

    ``` c
    #include <stdio.h>
    #include <string.h>

    int main(){
        char* upped = strdup("strtok,is,tricky,!!");
        char* start = strtok(upped, ",");
        do{
            printf("%s\n", start);
        }while((start = strtok(NULL, ",")));
        return 0;
    }
    ```

    **Output**

    ```
    strtok
    is
    tricky
    !!
    ```

    What happens when I change <span>`upped`</span> like this?

    ``` c
    char* upped = strdup("strtok,is,tricky,,,!!");
    ```

-   For integer parsing use <span>`long int strtol(const char *nptr, char **endptr, int base);`</span> or <span>`long long int strtoll(const char *nptr, char **endptr, int base);`</span>.

    What these functions do is take the pointer to your string <span>`*nptr`</span> and a <span>`base`</span> (ie binary, octal, decimal, hexadecimal etc) and an optional pointer <span>`endptr`</span> and returns a parsed value.

    ``` c
    int main(){
        const char *nptr = "1A2436";
        char* endptr;
        long int result = strtol(nptr, &endptr, 16);
        return 0;
    }
    ```

    Be careful though! Error handling is tricky because the function won’t return an error code. If you give it a string that is not a number it will return 0. This means you cant differentiate between a valid “0” and an invalid string. See the man page for more details on strol behavior with invalid and out of bounds values. A safer alternative is use to <span>`sscanf`</span> (and check the return value).

    ``` c
    int main(){
        const char *input = "0"; // or "!##@" or ""
        char* endptr;
        long int parsed = strtol(input, &endptr, 10);
        if(parsed == 0){
            // Either the input string was not a valid base-10 number or it really was zero!

        }
        return 0;
    }
    ```

-   <span>`void *memcpy(void *dest, const void *src, size_t n)`</span> moves <span>`n`</span> bytes starting at <span>`src`</span> to <span>`dest`</span>. **Be careful**, there is undefined behavior when the memory regions overlap. This is one of the classic works on my machine examples because many times valgrind won’t be able to pick it up because it will look like it works on your machine. When the autograder hits, fail. Consider the safer version below.

-   <span>`void *memmove(void *dest, const void *src, size_t n)`</span> does the same thing as above, but if the memory regions overlap then it is guaranteed that all the bytes will get copied over correctly. <span>`memcpy`</span> and <span>`memmove`</span> both in <span>`<string.h>`</span>? Because strings are essentially raw memory with a null byte at the end of them!

### Conventions/Errno

<span>**Conventions and errno, talk about what the unix conventions are for processes and what the errno conventions are**</span>

System Calls
------------

<span>**System Calls, talk about what a system call is and an aside for the practicalities of system calls and what actually happens**</span>

C Memory Model
--------------

### Structs

In low-level terms, a struct is just a piece of contiguous memory, nothing more. Just like an array, a struct has enough space to keep all of its members. But unlike an array, it can store different types. Consider the contact struct declared above

``` c
struct contact {
    char firstname[20];
    char lastname[20];
    unsigned int phone;
};

struct contact bhuvan;
```

``` c
/* a lot of times we will do the following typdef
 so we can just write contact contact1 */

typedef struct contact contact;
contact bhuvan;

/* You can also declare the struct like this to get
 it done in one statement */
typedef struct optional_name {
    ...
} contact;
```

If you compile the code without any optimizations and reordering, you can expect the addresses of each of the variables to look like this.

``` c
&bhuvan           // 0x100
&bhuvan.firstname // 0x100 = 0x100+0x00
&bhuvan.lastname  // 0x114 = 0x100+0x14
&bhuvan.phone     // 0x128 = 0x100+0x28
```

Because all your compiler does is say ‘hey reserve this much space, and I will go and calculate the offsets of whatever variables you want to write to’. The offsets are where the variable starts at. The phone variables starts at the <span>`0x128`</span>th bytes and continues for sizeof(int) bytes, but not always. **Offsets don’t determine where the variable ends though**. Consider the following hack that you see in a lot of kernel code.

``` c

typedef struct {
    int length;
    char c_str[0];
} string;

const char* to_convert = "bhuvan";
int length = strlen(to_convert);

// Let's convert to a c string
string* bhuvan_name;
bhuvan_name = malloc(sizeof(string) + length+1);
/*
Currently, our memory looks like this with junk in those black spaces
                ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
 bhuvan_name = |___|___|___|___|___|___|___|___|___|___|___|
                                                           
*/


bhuvan_name->length = length;
/*
This writes the following values to the first four bytes
The rest is still garbage
                ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ___
 bhuvan_name = | 0 | 0 | 0 | 6 |___|___|___|___|___|___|___|
                                                           
*/


strcpy(bhuvan_name->c_str, to_convert);
/*
Now our string is filled in correctly at the end of the struct

                ___ ___ ___ ___ ___ ___ ___ ___ ___ ___ ____
 bhuvan_name = | 0 | 0 | 0 | 6 | b | h | u | v | a | n | \0 |
                                                           ‾
*/

strcmp(bhuvan_name->c_str, "bhuvan") == 0 //The strings are equal!
```

#### Extra: Struct packing

Structs may require something called [padding](http://www.catb.org/esr/structure-packing/) (tutorial). **We do not expect you to pack structs in this course, just know that it is there** This is because in the early days (and even now) when you have to an address from memory you have to do it in 32bit or 64bit blocks. This also meant that you could only request addresses that were multiples of that. Meaning that

``` c
struct picture{
    int height;
    pixel** data;
    int width;
    char* enconding;
}
// You think picture looks like this. One box is four bytes
| h   data    w   encod |
|___ ___ ___ ___ ___ ___|
|___|___ ___|___|___ ___|
```

Would conceptually look like this

``` c
struct picture{
    int height;
    char slop1[4];
    pixel** data;
    int width;
    char slop2[4];
    char* enconding;
}

| h   ?   data    w   ?   encod |
|___ ___ ___ ___ ___ ___ ___ ___|
|___|___|___ ___|___|___|___ ___|
```

This is on a 64-bit system. This is not always the case because sometimes your processor supports unaligned accesses. What does this mean? Well there are two options you can set an attribute

``` c
struct __attribute__((packed, aligned(4))) picture{
    int height;
    pixel** data;
    int width;
    char* enconding;
}
// Will look like this
| h   data    w   encod |
|___ ___ ___ ___ ___ ___|
|___|___ ___|___|___ ___|
```

But now, every time I want to access <span>`data`</span> or <span>`encoding`</span>, I have to do two memory accesses. The other thing you can do is reorder the struct, although this is not always possible

``` c
struct picture{
    int height;
    int width;
    pixel** data;
    char* enconding;
}
// You think picture looks like this
| h   w    data   encod |
|___ ___ ___ ___ ___ ___|
|___|___|___ ___|___ ___|
```

### Strings in C

In C we have [Null Terminated](https://en.wikipedia.org/wiki/Null-terminated_string) strings rather than [Length Prefixed](https://en.wikipedia.org/wiki/String_(computer_science)#Length-prefixed) for historical reasons. What that means for your average everyday programming is that you need to remember the null character! A string in C is defined as a bunch of bytes until you reach ‘’ or the Null Byte.

### Two places for strings

Whenever you define a constant string (ie one in the form <span>`char* str = constant`</span>) That string is stored in the *data* or *lstlisting* segment that is **read-only** meaning that any attempt to modify the string will cause a segfault.

If one, however, <span>`malloc`</span>’s space, one can change that string to be whatever they want. Forgetting to NULL terminate a string is a big affect on the strings! Bounds checking is important. The heart bleed bug mentioned earlier in the wiki book is partially because of this.

Strings in C are represented as characters in memory. The end of the string includes a NULL (0) byte. So “ABC” requires four(4) bytes <span>`[A,B,C,\0`</span>. The only way to find out the length of a C string is to keep reading memory until you find the NULL byte. C characters are always exactly one byte each.

When you write a string literal <span>`ABC`</span> in an expression the string literal evaluates to a char pointer (<span>`char `</span>), which points to the first byte/char of the string. This means <span>`ptr`</span> in the example below will hold the memory address of the first character in the string.

#### String constants are constant

``` c
char array[] = "Hi!"; // array contains a mutable copy 
strcpy(array, "OK");

char *ptr = "Can't change me"; // ptr points to some immutable memory
strcpy(ptr, "Will not work");
```

String literals are character arrays stored in the code segment of the program, which is immutable. Two string literals may share the same space in memory. An example follows:

``` c
char *str1 = "Brandon Chong is the best TA";
char *str2 = "Brandon Chong is the best TA";
```

The strings pointed to by <span>`str1`</span> and <span>`str2`</span> may actually reside in the same location in memory.

Char arrays, however, contain the literal value which has been copied from the code segment into either the stack or static memory. These following char arrays do not reside in the same place in memory.

``` c
char arr1[] = "Brandon Chong didn't write this";
char arr2[] = "Brandon Chong didn't write this";
```

``` c
char *ptr = "ABC"
```

Some common ways to initialize a string include:

``` c
char *str = "ABC";
char str[] = "ABC";
char str[]={'A','B','C','\0'};
```

``` c
char ary[] = "Hello";
char *ptr = "Hello";
```

Example

The array name points to the first byte of the array. Both <span>`ary`</span> and <span>`ptr`</span> can be printed out:

``` c
char ary[] = "Hello";
char *ptr = "Hello";
// Print out address and contents
printf("%p : %s\n", ary, ary);
printf("%p : %s\n", ptr, ptr);
```

The array is mutable, so we can change its contents. Be careful not to write bytes beyond the end of the array though. Fortunately, “World” is no longer than “Hello”

In this case, the char pointer <span>`ptr`</span> points to some read-only memory (where the statically allocated string literal is stored), so we cannot change those contents.

``` c
strcpy(ary, "World"); // OK
strcpy(ptr, "World"); // NOT OK - Segmentation fault (crashes)
```

We can, however, unlike the array, we change <span>`ptr`</span> to point to another piece of memory,

``` c
ptr = "World"; // OK!
ptr = ary; // OK!
ary = (..anything..) ; // WONT COMPILE
// ary is doomed to always refer to the original array.
printf("%p : %s\n", ptr, ptr);
strcpy(ptr, "World"); // OK because now ptr is pointing to mutable memory (the array)
```

What to take away from this is that pointers \* can point to any type of memory while C arrays <span>\[</span><span>\]</span> can only point to memory on the stack. In a more common case, pointers will point to heap memory in which case the memory referred to by the pointer CAN be modified.

Pointers
--------

### Pointer Basics

#### Declaring a Pointer

A pointer refers to a memory address. The type of the pointer is useful - it tells the compiler how many bytes need to be read/written. You can declare a pointer as follows.

``` c
int *ptr1;
char *ptr2;
```

Due to C’s grammar, an <span>`int*`</span> or any pointer is not actually its own type. You have to precede each pointer variable with an asterisk. As a common gotcha, the following

``` c
int* ptr3, ptr4;
```

Will only declare <span>`*ptr3`</span> as a pointer. <span>`ptr4`</span> will actually be a regular int variable. To fix this declaration, keep the <span>`*`</span> preceding to the pointer

``` c
int *ptr3, *ptr4;
```

Keep this in mind for structs as well. If one does not typedef them, then the pointer goes after the type.

``` c
struct person *ptr3;
```

#### Reading/Writing with pointers

Let’s say that we declare a pointer <span>`int ptr`</span>. For the sake of discussion, let’s say that <span>`ptr`</span> points to memory address <span>`0x1000`</span>. If we want to write to a pointer, we can dereference and assign <span>`*ptr`</span>.

``` c
*ptr = 0; // Writes some memory.
```

What C will do is take the type of the pointer which is an <span>`int`</span> and writes <span>`sizeof(int)`</span> bytes from the start of the pointer, meaning that bytes <span>`0x1000`</span>, <span>`0x1001`</span>, <span>`0x1002`</span>, <span>`0x1003`</span> will all be zero. The number of bytes written depends on the pointer type. It is the same for all primitive types but structs are a little different.

### Pointer Arithmetic

You can add an integer to a pointer. However, the pointer type is used to determine how much to increment the pointer. For char pointers this is trivial because characters are always one byte:

``` c
char *ptr = "Hello"; // ptr holds the memory location of 'H'
ptr += 2; //ptr now points to the first'l'
```

If an int is 4 bytes then ptr+1 points to 4 bytes after whatever ptr is pointing at.

``` c
char *ptr = "ABCDEFGH";
int *bna = (int *) ptr;
bna +=1; // Would cause iterate by one integer space (i.e 4 bytes on some systems)
ptr = (char *) bna;
printf("%s", ptr);
/* Notice how only 'EFGH' is printed. Why is that? Well as mentioned above, when performing 'bna+=1' we are increasing the **integer** pointer by 1, (translates to 4 bytes on most systems) which is equivalent to 4 characters (each character is only 1 byte)*/
return 0;
```

Because pointer arithmetic in C is always automatically scaled by the size of the type that is pointed to, you can’t perform pointer arithmetic on void pointers.

You can think of pointer arithmetic in C as essentially doing the following

If I want to do

``` c
int *ptr1 = ...;
int *offset = ptr1 + 4;
```

Think

``` c
int *ptr1 = ...;
char *temp_ptr1 = (char*) ptr1;
int *offset = (int*)(temp_ptr1 + sizeof(int)*4);
```

To get the value. **Every time you do pointer arithmetic, take a deep breath and make sure that you are shifting over the number of bytes you think you are shifting over.**

### What is a void pointer?

A pointer without a type (very similar to a void variable). Void pointers are used when either a datatype you’re dealing with is unknown or when you’re interfacing C code with other programming languages. You can think of this as a raw pointer, or just a memory address. You cannot directly read or write to it because the void type does not have a size. For Example

``` c
void *give_me_space = malloc(10);
char *string = give_me_space;
```

This does not require a cast because C automatically promotes <span>`void*`</span> to its appropriate type. **Note:**

<span>`gcc`</span> and <span>`clang`</span> are not total ISO-C compliant, meaning that they will let you do arithmetic on a void pointer. They will treat it as a <span>`char *`</span> pointer. Do not do this because it may not work with all compilers!

Shell
-----

Look in the appendix for Life in the Terminal!

Common Bugs
-----------

``` c
void mystrcpy(char*dest, char* src) { 
  // void means no return value   
  while( *src ) { dest = src; src ++; dest++; }  
}
```

In the above code it simply changes the dest pointer to point to source string. Also the nuls bytes are not copied. Here’s a better version -

``` c
  while( *src ) { *dest = *src; src ++; dest++; } 
  *dest = *src;
```

Note it’s also usual to see the following kind of implementation, which does everything inside the expression test, including copying the nul byte.

``` c
  while( (*dest++ = *src++ )) {};
```

#### Double Frees

A double free error is when you accidentally attempt to free the same allocation twice.

``` c
int *p = malloc(sizeof(int));
free(p);

*p = 123; // Oops! - Dangling pointer! Writing to memory we don't own anymore

free(p); // Oops! - Double free!
```

The fix is first to write correct programs! Secondly, it’s good programming hygiene to reset pointers once the memory has been freed. This ensures the pointer can’t be used incorrectly without the program crashing.

Fix:

``` c
p = NULL; // Now you can't use this pointer by mistake
```

### Returning pointers to automatic variables

``` c
int *f() {
    int result = 42;
    static int imok;
    return &imok; // OK - static variables are not on the stack
    return &result; // Not OK
}
```

Automatic variables are bound to stack memory only for the lifetime of the function. After the function returns it is an error to continue to use the memory. \#\# Insufficient memory allocation

``` c
struct User {
   char name[100];
};
typedef struct User user_t;

user_t *user = (user_t *) malloc(sizeof(user));
```

In the above example, we needed to allocate enough bytes for the struct. Instead, we allocated enough bytes to hold a pointer. Once we start using the user pointer we will corrupt memory. The correct code is shown below.

``` c
struct User {
   char name[100];
};
typedef struct User user_t;

user_t * user = (user_t *) malloc(sizeof(user_t));
```

### Buffer overflow/ underflow

Famous example: Heart Bleed (performed a memcpy into a buffer that was of insufficient size). Simple example: implement a strcpy and forget to add one to strlen, when determining the size of the memory required.

``` c
#define N (10)
int i = N, array[N];
for( ; i >= 0; i--) array[i] = i;
```

C does not check that pointers are valid. The above example writes into <span>`array[10]`</span> which is outside the array bounds. This can cause memory corruption because that memory location is probably being used for something else. In practice, this can be harder to spot because the overflow/underflow may occur in a library call e.g.

``` c
gets(array); // Let's hope the input is shorter than my array!
```

##### Strings require strlen(s)+1 bytes

Every string must have a null byte after the last characters. To store the string “Hi” it takes 3 bytes: <span>\[</span>H<span>\]</span> <span>\[</span>i<span>\]</span> <span>\[</span>.

``` c
  char *strdup(const char *input) {  /* return a copy of 'input' */
    char *copy;
    copy = malloc(sizeof(char*));     /* nope! this allocates space for a pointer, not a string */
    copy = malloc(strlen(input));     /* Almost...but what about the null terminator? */
    copy = malloc(strlen(input) + 1); /* That's right. */
    strcpy(copy, input);   /* strcpy will provide the null terminator */
    return copy;
}
```

### Using uninitialized variables

``` c
int myfunction() {
  int x;
  int y = x + 2;
...
```

Automatic variables hold garbage (whatever bit pattern happened to be in memory). It is an error to assume that it will always be initialized to zero.

### Assuming Uninitialized memory will be zeroed

``` c
void myfunct() {
   char array[10];
   char *p = malloc(10);
```

Automatic (temporary variables) are not automatically initialized to zero. Heap allocations using malloc are not automatically initialized to zero.

Logic and Program flow mistakes
-------------------------------

### Equal vs. equality

``` c
int answer = 3; // Will print out the answer.
if (answer = 42) { printf("I've solved the answer! It's %d", answer);}
```

### Undeclared or incorrectly prototyped functions

``` c
time_t start = time();
```

The system function ‘time’ actually takes a parameter (a pointer to some memory that can receive the time\_t structure). The compiler did not catch this error because the programmer did not provide a valid function prototype by including <span>`time.h`</span>

### Extra Semicolons

``` c
for(int i = 0; i < 5; i++) ; printf("I'm printed once");
while(x < 10); x++ ; // X is never incremented
```

However, the following code is perfectly OK.

``` c
for(int i = 0; i < 5; i++){
    printf("%d\n", i);;;;;;;;;;;;;
}
```

It is OK to have this kind of code, because the C language uses semicolons (;) to separate statements. If there is no statement in between semicolons, then there is nothing to do and the compiler moves on to the next statement

Topics
------

-   C Strings representation

-   C Strings as pointers

-   char p<span>\[</span><span>\]</span>vs char\* p

-   Simple C string functions (strcmp, strcat, strcpy)

-   sizeof char

-   sizeof x vs x\*

-   Heap memory lifetime

-   Calls to heap allocation

-   Deferencing pointers

-   Address-of operator

-   Pointer arithmetic

-   String duplication

-   String truncation

-   double-free error

-   String literals

-   Print formatting.

-   memory out of bounds errors

-   static memory

-   fileio POSIX vs. C library

-   C io fprintf and printf

-   POSIX file IO (read, write, open)

-   Buffering of stdout

Questions/Exercises
-------------------

-   What does the following print out?

    ``` c
    int main(){
    fprintf(stderr, "Hello ");
    fprintf(stdout, "It's a small ");
    fprintf(stderr, "World\n");
    fprintf(stdout, "place\n");
    return 0;
    }
    ```

-   What are the differences between the following two declarations? What does <span>`sizeof`</span> return for one of them?

    ``` c
    char str1[] = "bhuvan";
    char *str2 = "another one";
    ```

-   What is a string in c?

-   Code up a simple <span>`my_strcmp`</span>. How about <span>`my_strcat`</span>, <span>`my_strcpy`</span>, or <span>`my_strdup`</span>? Bonus: Code the functions while only going through the strings *once*.

-   What should the following usually return?

    ``` c
    int *ptr;
    sizeof(ptr);
    sizeof(*ptr);
    ```

-   What is <span>`malloc`</span>? How is it different than <span>`calloc`</span>. Once memory is <span>`malloc`</span>ed how can I use <span>`realloc`</span>?

-   What is the <span>`&`</span> operator? How about <span>`*`</span>?

-   Pointer Arithmetic. Assume the following addresses. What are the following shifts?

    ``` c
    char** ptr = malloc(10); //0x100
    ptr[0] = malloc(20); //0x200
    ptr[1] = malloc(20); //0x300
    ```

    -   <span>`ptr + 2`</span>

    -   <span>`ptr + 4`</span>

    -   <span>`ptr[0] + 4`</span>

    -   <span>`ptr[1] + 2000`</span>

    -   <span>`*((int)(ptr + 1)) + 3`</span>

-   How do we prevent double free errors?

-   What is the printf specifier to print a string, <span>`int`</span>, or <span>`char`</span>?

-   Is the following code valid? If so, why? Where is <span>`output`</span> located?

    ``` c
    char *foo(int var){
    static char output[20];
    snprintf(output, 20, "%d", var);
    return output;
    }
    ```

-   Write a function that accepts a string and opens that file prints out the file 40 bytes at a time but every other print reverses the string (try using POSIX API for this).

-   What are some differences between the POSIX filedescriptor model and C’s <span>`FILE*`</span> (ie what function calls are used and which is buffered)? Does POSIX use C’s <span>`FILE*`</span> internally or vice versa?

Rapid Fire: Pointer Arithmetic
------------------------------

Pointer arithmetic is really important! You need to know how many bytes each pointer is moved by with each addition. The following is a rapid fire section. We’ll use the following definitions

``` c
int *int_; // sizeof(int) == 4;
long *long_; // sizeof(long) == 8;
char *char_;
int *short_; //sizeof(short) == 2;
int **int_ptr; // sizeof(int*) == 8;
```

How many bytes are moved over from the following additions?

1.  <span>`int_ + 1`</span>

2.  <span>`long_ + 7`</span>

3.  <span>`short_ - 6`</span>

4.  <span>`short_ - sizeof(long)`</span>

5.  <span>`long_ - sizeof(long) + sizeof(int_)`</span>

6.  <span>`long_ - sizeof(long) / sizeof(int)`</span>

7.  <span>`(char*)(int_ptr + sizeof(long)) + sizeof(int_)`</span>

### Rapid Fire Solutions

1.  4

2.  56

3.  -12

4.  -16

5.  0

6.  -16

7.  72
