### Needed tools
* Git
* CMake
* SDL
* SDL_image
* SDL_mixer
* GLEW (optional)

## Windows

Create a directory structure that looks like this:

```
path
|-- include
|   |-- GL
|   |   `--<GLEW headers>
|   `-- <SDL headers>
`-- lib
    |-- x64
    |   `-- <64-bit libraries>
    `-- x86
        `-- <86-bit libraries>
```

Set `SDLDIR` environment variable to point to the path above.

Create a new directory adjacent to Tank's source code and now you can invoke CMake in Visual Studio command prompt. Use:
```
cmake ../tank -DCMAKE_PREFIX_PATH="%SDLDIR%" -DCMAKE_LIBRARY_PATH="%SDLDIR%\lib\<bits>" -G"<generator of your choice>"
```

Remember to copy libraries' DLLs to `bin` directory before running the game!

## Linux

After installing all the dependencies through your distribution's package manager, `cmake ../tank` should work fine.