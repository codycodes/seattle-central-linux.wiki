**What is the difference between bello, pello, and cello?**

In this case, the differences are as follows:

* `bello` = bash - The program is interpreted by raw interpreting. This means that the source code does not need to be built, rather it only needs to be installed.

> #!/bin/bash  
> printf "Hello World\n"  

* `pello` = python - The program is interpreted by byte compiling. Demonstrates the bytecode compiling of source code into multiple files and then installing those pre-optimized files.

> #!/usr/bin/env python  
> print("Hello World")  

* `cello` = C (also an instrument) - The program is natively compiled. This is the process of compiling source code into machine code and installing the resulting executables.

> #include <stdio.h>  
> int main(void) {  
>  printf("Hello World\n");  
>  return 0;  
> }  

**What is source code?**

Source code is the pre-compiled human-readable version of code which you typically see when you're writing and reading it on a computer screen. At its most fundamental level it is an abstracted form of the instructions which you are specifying the computer to carry out. It is written with a programming language such as C, bash, python, or countless others!


**What is natively compiled code?  Interpreted code? Byte compiled code?**

The process of taking human-readable source code and transforming it into machine-code instructions can be boiled down to three possibilities:

1. Natively compiled code is software written in a programming language which is compiled directly into machine code, the result of which is output and contained in a binary executable file. After the compilation process for the source-code is complete and the result is stored in the binary file, the compiler is no longer required for this to run the program, and now only the binary executable is required to run the program.

2. Interpreted code can be subdivided into two sections: raw and byte; but regardless of this distinction, the main distinguishing factor is that interpreted code is unlike compiled code in that it is not compiled before but rather interpreted at runtime. When the source code is executed, it is run step-by-step and interpreted by a program called a Language Interpreter, or Language Virtual Machine. Raw interpreted code isn't compiled whatsoever and is interpreted "as-is", while byte code is compiled before being interpreted. The beauty of using such languages is that they are platform independent, which means that whichever machine the LVM runs on, the interpreted machine also runs on.

3. To drill down deeper, byte compiled code is part of the interpreted code family, with the main difference being that there is an intermediary compilation process which occurs between the time you run your program and the time your instruction is executed; executing code this way is an intermediary between natively compiled code and interpreted code in that you're not compiling your entire program, but potentially just a single instruction, which is then processed by the Language Virtual Machine. Using byte is typically faster than raw-interpreting.


**How do you make a software license?**

Software should always be distributed with a software license; to make a license file, you'll want to choose a license and put the text of the license into a `LICENSE` file which can then be distributed with the source code for the program. Once you have the `LICENSE` file on your computer, you're able to use it in conjunction with source code for your program and distribute it first by creating a gzip-compressed _tarball_ of all the files. For example with the pello program above, after creating all files for the program (including the `LICENSE` file), you can move them all to the same folder and generate the _tarball_ with the following command:

`tar -cvzf pello-1.1.1.tar.gz pello-1.1.1` , where 1.1.1 is the version of `pello`.


**What is the purpose of each of the directories listed below:**
>/home/user/rpmbuild/  
>|-- BUILD  
>|-- RPMS  
>|-- SOURCES  
>|-- SPECS  
>-- SRPMS  

The purpose of each of these directories is as follows:

**DIRECTORY**|**Purpose**
:-----:|:-----:
`BUILD`| Useful for investigating when builds fail; various `%buildroot` directories provide additional information to logs when packages are built.
`RPMS`| Storage for binary RPMs which are organized by architecture (e.g. `noarch` or `x86\_64`).
`SOURCES`| Packager stores compressed source code archives and packages here.
`SPECS`| Where the packager stores `SPEC` files.
`SRPMS`| If the command `rpmbuild` is used to build an *SRPM* or *Source RPM* rather than a binary RPM.

You can use the command `rpmdev-setuptree` if you've installed some or all the following packages:

`yum install gcc rpm-build rpm-devel rpmlint make python bash coreutils diffutils patch rpmdevtools`

Based on accordance with the Filesystem Hierarchy Standard, there is a specification of which directory files should be located; files installed from RPM packages should be places according to this standard. An executable belongs in the directory that is accessible via the system variable `$PATH`.
