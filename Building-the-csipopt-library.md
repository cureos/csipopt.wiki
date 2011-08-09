Included in the repository there is now a VS 2010 (.NET 4) solution for building a class library containing the C# Ipopt interface. The solution is located in the folder _Cureos.Numerics_ and it contains both a class library project and a small test application (again, the HS071 problem).
The library (and application) can be built in Debug or Release mode, for the x86 or the x64 platform.

## Prerequisites
Download the latest Ipopt binaries from the [COIN-OR binary repository](http://www.coin-or.org/download/binary/Ipopt/). At the time of writing this is [version 3.9.2](http://www.coin-or.org/download/binary/Ipopt/Ipopt-3.9.2-win32-win64-dll.7z).
Unpack the archive using [7-Zip](http://www.7-zip.org/). Copy the _Lib_ sub-folder to a folder _Ipopt_ that is located side by side with the folder where _csipopt_ resides. In the _Lib_ folder, rename the _Win32_ folder to _x86_.

## Building the class library and hs071_cs application
Open the _Cureos.Numerics_ solution in the _Cureos.Numerics_ folder. Select desired build configuration (Debug or Release, x86 or x64) and build the solution.
