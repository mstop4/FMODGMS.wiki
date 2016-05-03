Welcome to the FMODGMS wiki!

### How to get a game using FMODGMS running on Ubuntu

(work in progress)

1) Open up the Terminal and install *OpenAL*:

    sudo apt-get install libopenal1

This is required to run any game made with *GameMaker:Studio*. Currently, there is no way to disable *OpenAL* in favour of using *FMOD Studio*.

2) Download *FMOD Studio* Programmer’s API and Low Level Programmer API 1.08 for Linux from the [FMOD website](http://www.fmod.org/download/). Extract the contents of the tar file to a folder.

3) Copy the x86 libraries to /usr/local/lib using the Terminal:

    cd /path/to/fmodstudioapi108XXlinux/api/lowlevel/lib/x86
    sudo cp libfmod* /usr/local/lib

4) Add and export the library path:

    LD_LIBRARY_PATH=/usr/local/lib
    export LD_LIBRARY_PATH

5) Run the game to verify that *FMODGMS* is working with it.
