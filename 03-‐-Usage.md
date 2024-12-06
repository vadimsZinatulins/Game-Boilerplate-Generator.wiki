In order to use `gbgen` you must always specify the name for your game:
```
# Or just with -n
path/to/build/gbgen --name MyGame
```
# Help
You can list all accepted arguments with `--help`
```bash
# Or just with -h
path/to/build/gbgen --help
```
# Extensions
You can generate the project with some extra supports
## SDL3-Image
In order to generate your project with SDL3-Image support, you can use the following argument:
```bash
path/to/build/gbgen --name MyGame --with-sdl-image
```
## Math library
This is a custom math library. It is very basic and contains the most used functionalities in game development. Here is how you can generate the project with math support:
```bash
path/to/build/gbgen --name MyGame --with-math
```
⚠️Note that math library support is still under development. So expect some functionalities to be missing.