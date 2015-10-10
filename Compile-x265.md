# Build & Compile x265
This page allow to compile & build for
* Visual Studio 2015
* Intel C Compiler 2016 (with Visual Studio 2013)

## Note
Make sure `yasm.exe` is installed on `Windows` folder, not `system32` or `SysWOW64`

# Compile Code
## Microsoft Visual Studio 2015
### build-all.bat
```
@echo off
if "%VS140COMNTOOLS%" == "" (
  msg "%username%" "Visual Studio 14 not detected"
  exit 1
)
if not exist x265.sln (
  call make-solutions.bat
)
if exist x265.sln (
  call "%VS140COMNTOOLS%\..\..\VC\vcvarsall.bat"
  MSBuild /property:Configuration="Release" x265.sln
  MSBuild /property:Configuration="Debug" x265.sln
  MSBuild /property:Configuration="RelWithDebInfo" x265.sln
)

```
### make-solutions.bat
```
@echo off
::
:: run this batch file to create a Visual Studio solution file for this project.
:: See the cmake documentation for other generator targets
::
cmake -G "Visual Studio 14 Win64" ..\..\source && cmake-gui ..\..\source
```
### multilib.bat
```
@echo off
if "%VS140COMNTOOLS%" == "" (
  msg "%username%" "Visual Studio 14 not detected"
  exit 1
)

call "%VS140COMNTOOLS%\..\..\VC\vcvarsall.bat"

@mkdir 12bit
@mkdir 10bit
@mkdir 8bit

@cd 12bit
cmake -G "Visual Studio 14 Win64" ../../../source -DHIGH_BIT_DEPTH=ON -DEXPORT_C_API=OFF -DENABLE_SHARED=OFF -DENABLE_CLI=OFF -DMAIN12=ON
if exist x265.sln (
  MSBuild /property:Configuration="Release" x265.sln
  copy/y Release\x265-static.lib ..\8bit\x265-static-main12.lib
)

@cd ..\10bit
cmake -G "Visual Studio 14 Win64" ../../../source -DHIGH_BIT_DEPTH=ON -DEXPORT_C_API=OFF -DENABLE_SHARED=OFF -DENABLE_CLI=OFF
if exist x265.sln (
  MSBuild /property:Configuration="Release" x265.sln
  copy/y Release\x265-static.lib ..\8bit\x265-static-main10.lib
)

@cd ..\8bit
if not exist x265-static-main10.lib (
  msg "%username%" "10bit build failed"
  exit 1
)
if not exist x265-static-main12.lib (
  msg "%username%" "12bit build failed"
  exit 1
)
cmake -G "Visual Studio 14 Win64" ../../../source -DEXTRA_LIB="x265-static-main10.lib;x265-static-main12.lib" -DLINKED_10BIT=ON -DLINKED_12BIT=ON
if exist x265.sln (
  MSBuild /property:Configuration="Release" x265.sln
  :: combine static libraries (ignore warnings caused by winxp.cpp hacks)
  move Release\x265-static.lib x265-static-main.lib
  LIB.EXE /ignore:4006 /ignore:4221 /OUT:Release\x265-static.lib x265-static-main.lib x265-static-main10.lib x265-static-main12.lib
)

pause
```
### Use Intel instead of Microsoft compiler
Add `-T "Intel C++ Compiler XE 16.0"` after `-G "Visual Studio 14 Win64"` in order to use Intel Compiler via Visual Studio. [Note](https://software.intel.com/en-us/articles/build-the-visual-c-2010-project-with-msbuild-and-intel-c-compiler-from-command-line)

## Intel C Compiler 2016
### make-makefile.bat
```
@echo off
::
:: run this batch file to create an Intel C++ 2016 NMake makefile for this project.
:: See the cmake documentation for other generator targets
::
if "%ICPP_COMPILER16%" == "" (
  msg "%username%" "Intel C++ 2016 not detected"
  pause
  exit 1
)
call "%ICPP_COMPILER16%\bin\compilervars.bat" intel64
set CC=icl /Qstd=c++11 /Qoption,cpp,--no_user_defined_literals
set CXX=icl /Qstd=c++11 /Qoption,cpp,--no_user_defined_literals
cmake -G "NMake Makefiles" ..\..\source && cmake-gui ..\..\source
```