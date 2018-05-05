*What is the difference between bello, pello, and cello?*

* `bello` = bash

> #!/bin/bash  
> printf "Hello World\n"  

 * The program is natively compiled.

* `pello` = python


 * The program is interpreted by raw interpreting.

* `cello` = C (also an instrument)


 * The program is interpreted by byte compiling.

*What is source code?*

Source code is the pre-compiled human-readable version of code which you typically see when you're writing and reading it on a computer screen. At its most fundamental level it is an abstracted form of the instructions which you are specifying the computer to carry out. It is written with a programming language such as C, bash, python, or countless others!

*What is natively compiled code?  Interpreted code? Byte compiled code?*

The process of taking human-readable source code and transforming it into machine-code instructions can be boiled down to three methods:

1. Natively compiled code is software written in a programming language which is compiled directly into machine code, the result of which is output and contained in a binary executable file. After the compilation process for the source-code is complete and the result is stored in the binary file, the compiler is no longer required for this to run the program, and now only the binary executable is required to run the program.

2. Interpreted code can be subdivided into two sections: raw and byte; but regardless of this distinction, the main distinguishing factor is that interpreted code is unlike compiled code in that it is not compiled before but rather interpreted at runtime. When the source code is executed, it is run step-by-step and interpreted by a program called a Language Interpreter, or Language Virtual Machine. The beauty of using such languages is that they are platform independent, which means that whichever machine the LVM runs on, the interpreted machine also runs on.

3. To drill down deeper, byte compiled code is part of the interpreted code family, with the main difference being that there is an intermediary compilation process which occurs between the time you run your program and the time your instruction is executed; executing code this way is an intermediary between natively compiled code and interpreted code in that you're not compiling your entire program, but just a single instruction, which is then processed by the Language Virtual Machine.

*How do you make a software license?*

* 

*What is the purpose of each of the directories listed below:*
>/home/user/rpmbuild/  
>|-- BUILD  
>|-- RPMS  
>|-- SOURCES  
>|-- SPECS  
>-- SRPMS  

You can use the command `rpmdev-setuptree` if you've installed some or all the following packages:

`yum install gcc rpm-build rpm-devel rpmlint make python bash coreutils diffutils patch rpmdevtools`

The purpose of these directories
