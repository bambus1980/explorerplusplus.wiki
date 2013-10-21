Requirements:
* Visual Studio 2010
* Boost C++ libraries
* Pantheios
    * STLSoft

## Boost
First, you'll need to download and setup the [Boost](http://www.boost.org/) libraries. Explorer++ uses version **1.54.0** of Boost. Other versions will probably work, though they haven't been tested.

Once you've downloaded and extracted Boost, add an environment variable that points to the Boost installation directory:

`BOOST := C:\Program Files (x86)\boost\boost_1_54_0`

This environment variable will then be used then be used by the Explorer++ project to locate the Boost headers. For additional information, see the Boost [getting started guide](http://www.boost.org/doc/libs/release/more/getting_started/windows.html).

## Pantheios
[Pantheios](http://www.pantheios.org/) is a C/C++ logging library. To get started, download and extract it. Since Pantheios depends on [STLSoft](http://www.stlsoft.org/), you'll also need to download and extract that. Explorer++ uses version **1.0.1-beta212** of Pantheios, along with version **1.9.109** of STLSoft. Other versions should work equally well.

Now add two environment variables:

`PANTHEIOS := C:\pantheios-1.0.1-beta212`

`STLSOFT := C:\stlsoft-1.9.109`

## Compiling
Clone the Explorer++ repository, or download a copy of the code into a directory of your choice, and then open `Explorer++\Explorer++.sln`. From within Visual Studio, select `Debug` > `Start Without Debugging` to compile and run the program.

### Visual Studio 2012 and 2013
Currently, there are some minor incompatibilities that prevent Explorer++ from been compiled with either VS2012 or VS2013. If you would prefer to use a newer version of the IDE, and you have VS2010 installed, you can use [multi-targeting](http://blogs.msdn.com/b/vcblog/archive/2009/12/08/c-native-multi-targeting.aspx) to build Explorer++.