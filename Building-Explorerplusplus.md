Requirements:
* Visual Studio 2017, 2019 (recommended)
* Windows 10 SDK

## NuGet dependencies
There are a few dependencies that are managed via NuGet and the relevant packages should be restored automatically when building with Visual Studio. If the packages aren't restored, you can use the following command to restore them manually:

`nuget restore Explorer++\Explorer++.sln`

## Compiling
Open `Explorer++\Explorer++.sln`. From within Visual Studio, select `Debug` > `Start Without Debugging` to compile and run the program.

## Translations
Building the program in release mode will also build all of the translations. The resulting DLLs can then be used with Explorer++.