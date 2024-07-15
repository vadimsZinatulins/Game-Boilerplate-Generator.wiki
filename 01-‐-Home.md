# Introduction
The goal of this project is to facilitate the creation of [SDL3](https://wiki.libsdl.org/SDL3/FrontPage) projects. The `configuration & build` is done with `cmake` and then the `gbgen` executable is used used to build another `cmake` project.

The generated `cmake` project fetches SDL3 (this takes a while during the `configuration` stage, so please be patient), generates a Game Engine (if it can be considered a Game Engine) called `Basic Engine` (or `be`) that handles a lot of SDL3 specific operations that generally every SDL3 will have to do (in one way or another).
## Why not build a library?
> If the generated project includes a lot of SDL3 boilerplate code, why not just create a library for it?

Yes I could create a library to represent `be` and handle all of the SDL3 boilerplate code. But by generating the project this way I find it much easier to modify the "engine" to my needs. It is no longer just an immutable library, it is code that is part of the project that will have different changes from one game to another to accommodate game specific requirements.

# Index
- [Installation](https://github.com/vadimsZinatulins/Game-Boilerplate-Generator/wiki/Installation)
- [Usage](https://github.com/vadimsZinatulins/Game-Boilerplate-Generator/wiki/Usage)
- [Generated Project](https://github.com/vadimsZinatulins/Game-Boilerplate-Generator/wiki/04-%E2%80%90-Generated-Project)