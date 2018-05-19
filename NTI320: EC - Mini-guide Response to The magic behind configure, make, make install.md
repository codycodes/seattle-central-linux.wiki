### `configure` script

When we run `./configure`, we're ensuring that the we have the dependencies required for the program we're installing, and also targets our system architecture.

### Building software with `make`

The `make` command looks into what's called a `Makefile`, which has a defined set of tasks to create a compiled version of the source code we wish to build. Generally when you download a *tarball* of code that you'd like to install on your system, you don't get an actual `Makefile`, but rather a template file called `Makefile.in`, which is used by the `configure` script to a Makefile specifically for your system.

### Installing your now built code with `make install`

When your source code is built and ready to run, we use the `make install` command to install 
