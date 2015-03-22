# Segfault
## Building
Segfault uses premake 4 to generate makefiles, visual studio projects etc.

Two platforms are supported; the native platform compiles for your current platform eg. windows or linux; and the rpi platform uses a cross compiler to compile for the raspberry pi. This is currently only supported on windows.

### Windows
The premake binary can be found in the tools folder. Run it using: `tools/premake4 --help` to show available actions.

#### Native
To generate solution files for visual studio 2013, run `tools/premake4 vs2013`, the generate solution file can be found in the _build_ folder.

The script _generate_vs2013.sh_ can be run to automatically generate the solution, if _--open_ is passed as an argument, the solution will automatically open in visual studio.

#### Rpi
To cross compile for raspberry on windows, you need a cross compiler. It can be found here: [http://releases.linaro.org/14.04/components/toolchain/binaries/gcc-linaro-arm-linux-gnueabihf-4.8-2014.04_win32.zip](http://releases.linaro.org/14.04/components/toolchain/binaries/gcc-linaro-arm-linux-gnueabihf-4.8-2014.04_win32.zip). Generate a makefile using `tools/premake4 gmake` and compile by running `make -C build config=debug_rpi verbose=false <target>` to compile with debug symbols. Use SensorApp as <target> to compile the main program.

The script _build_rpi.sh_ can also be used to directly compile for the raspberry. If an argument is provided, that target will be compiled, otherwise SensorApp will be used.
