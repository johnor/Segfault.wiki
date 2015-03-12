# Segfault
## Building
Segfault uses premake 4 to generate makefiles, visual studio projects etc.

Two platforms are supported; the native platform compiles for your current platform eg. windows or linux; and the rpi platform uses a cross compiler to compile for the raspberry pi. This is currently only supported on windows.

### Windows
The premake binary can be found in the tools folder. Run it using: `tools/premake4 --help` to show available actions.

To generate solution files for visual studio 2013, run `tools/premake4 vs2013`, the generate solution file can be found in the _build_ folder.

The script _generate_vs2013.sh_ can be run to automatically generate the solution, if _--open_ is passed as an argument, the solution will automatically open in visual studio.
