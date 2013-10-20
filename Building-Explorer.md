Requirements:
* Visual Studio 2010
* Boost C++ libraries

## Boost
First, you'll need to download and setup the [Boost](http://www.boost.org/) libraries. Explorer++ uses version **1.54.0** of Boost. Other versions will probably work, though they haven't been tested.

Once you've downloaded and extracted Boost, add an environment variable that points to the Boost installation directory:

`BOOST := C:\Program Files (x86)\boost\boost_1_54_0`

This environment variable will then be used then be used by the Explorer++ project to locate the Boost headers. For additional information, see the Boost [getting started guide](http://www.boost.org/doc/libs/release/more/getting_started/windows.html).

## Compiling
Clone the Explorer++ repository, or download a copy of the code into a directory of your choice, and then open `Explorer++\Explorer++.sln`. From within Visual Studio, select `Debug` > `Start Without Debugging` to compile and run the program.

### Visual Studio 2012 and 2013
Currently, there are some minor incompatibilities that prevent Explorer++ from been compiled with either VS2012 or VS2013. If you would prefer to use a newer version of the IDE, and you have VS2010 installed, you can use [multi-targeting](http://blogs.msdn.com/b/vcblog/archive/2009/12/08/c-native-multi-targeting.aspx) to build Explorer++.