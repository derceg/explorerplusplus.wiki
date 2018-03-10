Requirements:
* Visual Studio 2015 (earlier versions may work as well)
* Windows 7.1 SDK
* Boost C++ libraries
* Pantheios
    * STLSoft

## Boost
First, you'll need to download and setup the [Boost](http://www.boost.org/) libraries. Explorer++ uses version **1.60.0** of Boost. Other versions will probably work, though they haven't been tested.

Once you've downloaded and extracted Boost, add an environment variable that points to the Boost installation directory:

`BOOST := C:\Program Files (x86)\boost\boost_1_60_0`

This environment variable will then be used then be used by the Explorer++ project to locate the Boost headers. For additional information, see the Boost [getting started guide](http://www.boost.org/doc/libs/release/more/getting_started/windows.html).

## Pantheios
[Pantheios](http://www.pantheios.org/) is a C/C++ logging library. To get started, download and extract it. Since Pantheios depends on [STLSoft](http://www.stlsoft.org/), you'll also need to download and extract that. Explorer++ uses version **1.0.1-beta216** of Pantheios, along with version **1.9.124** of STLSoft. Other versions should work equally well.

Now add two environment variables:

`PANTHEIOS := C:\pantheios-1.0.1-beta216`

`STLSOFT := C:\stlsoft-1.9.124`

### Building Pantheios
Open a [Visual Studio Developer Command Prompt](https://docs.microsoft.com/en-us/dotnet/framework/tools/developer-command-prompt-for-vs). Then, switch to the Pantheios build directory and build the core libraries:

For 32-bit: `cd build\vc14`

For 64-bit: `cd build\vc14.x64`

`nmake build.libs`

## Compiling
Clone the Explorer++ repository, or download a copy of the code into a directory of your choice, and then open `Explorer++\Explorer++.sln`. From within Visual Studio, select `Debug` > `Start Without Debugging` to compile and run the program.

For an example of the steps that you'll need to go through to build Explorer++, as well as an example of how you might script the build, refer to the `before_build` section in [appveyor.yml](https://github.com/derceg/explorerplusplus/blob/ea1527b577a946f7703af75105bed43a149c4e90/appveyor.yml).

## Translations
Building the program in release mode will also build all of the translations. The resulting DLLs can then be used with Explorer++.