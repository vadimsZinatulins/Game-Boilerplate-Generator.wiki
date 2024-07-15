# Installation
## Requirements
Make sure you have the following tools installed:
- C++ Compiler
- CMake
- Git
## Build
Using `git` fetch the project with the following command and then `cd` into fetched directory:
```bash
git clone https://github.com/vadimsZinatulins/Game-Boilerplate-Generator.git
cd Game-Boilerplate-Generator
```
From there run the following commands:
```bash
cmake -B build
cmake --build build/
```
The first command will create `build/` directory and make some `cmake` configuration.

The second command will build the project inside build.

Every time you want a fresh start of this project, just delete the `build/` directory and run those `cmake` commands again.

### Optional
For convenience, you can install the project in your system, this will allow you to use the project from anywhere (or you can setup [`env variables`](https://en.wikipedia.org/wiki/Environment_variable) to point to the executable).

For this, you need to build the project in `release` configuration
```cmake
cmake --build build/ --config Release
```
And then you can install it:
```
# In Linux you'll have to run it with `sudo`
cmake --install build/
```
# Next step
How to [use](https://github.com/vadimsZinatulins/Game-Boilerplate-Generator/wiki/Usage) it.