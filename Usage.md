# Usage
In order to use `gbgen` you must always specify the name for your game:
```
# Or just with -n
path/to/build/gbgen --name MyGame
```
## Help
You can list all accepted arguments with `--help`
```bash
# Or just with -h
path/to/build/gbgen --help
```
## Extensions
You can generate the game with some extra supports
### Vulkan
In order to generate your project with Vulkan support, you can use the following argument:
```bash
path/to/build/gbgen --name MyGame --with-vulkan
```
⚠️Note that vulkan support is still under development