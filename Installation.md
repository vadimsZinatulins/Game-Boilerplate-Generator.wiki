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