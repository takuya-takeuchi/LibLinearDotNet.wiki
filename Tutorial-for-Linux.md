# Requirements
* [LIBLINEAR](https://github.com/cjlin1/liblinear/)
  * 2.00
* Compiler
  * [GCC](https://gcc.gnu.org/)
    * 7 or higher
  * [Clang](https://clang.llvm.org/)
    * 4 or higher
* [.NET Core 2.0](https://www.microsoft.com/net/core)

# How to build LIBLINEAR
1. Change to liblinear directory
1. Type the following code in a console:
```
gcc -shared -fPIC linear.cpp -o liblinear.so
```
Or
```
g++ -shared -fPIC linear.cpp -o liblinear.so
```
Or
```
clang -shared -fPIC linear.cpp -o liblinear.so
```
After this, ***liblinear.so*** will be generated in liblinear.

# How to build LibLinearDotNet by Command Line
## Preparations
1. Install .NET Core 2.0 by following the [official page](https://www.microsoft.com/net/core)
## Build
1. Open **LibLinearDotNet\src\LibLinearDotNet** in console
1. Type the following code in a console:
```
dotnet restore
dotnet msbuild /p:DefineConstants=LINUX /p:Configuration=Release
```
Or
```
dotnet restore
dotnet msbuild /p:DefineConstants=LINUX /p:Configuration=Debug
```