The Magic Lantern Authoring Toolkit may be built using Visual Studio 2022.

These instructions build the ATK for the Magic Lantern Studio SDK and tools.

## Table of Contents

* [Dependencies](#dependencies)
* [Visual Studio Build Instructions](#visual-studio-build-nstructions)

# Dependencies

The following dependencies are required to build these libraries:

* [Environment Variables](https://github.com/magic-lantern-studio/mle-documentation/wiki/SDK-Build-Environment-using-Microsoft-Visual-Studio#environment-variables)

# Visual Studio Build Instructions

These instructions build the Magic Lantern ATK libraries for the Windows platform.

## **Build the Magic Lantern Authoring Toolkit**

These instructions build the Magic Lantern Studio Authoring Toolkit, ATK, for the Inventor platform. 

  * Visual Studio 2022 Solution: _"%MLE_HOME%\ATK\win32\build\msvc17\ATK.sln"_
  * Visual Studio 2017 Solution: _"%MLE_HOME%\ATK\win32\build\msvc15\ATK.sln"_ (**Obsolete**)
  * Visual Studio 2010 Solution: _"%MLE_HOME%\ATK\win32\build\msvc10\ATK.sln"_ (**Obsolete**)
  * Visual Studio 2005 Solution: _"%MLE_HOME%\ATK\win32\build\msvc8\ATK.sln"_ (**Obsolete**)
  * Visual Studio v6.0 Workspace: _"%MLE_HOME%\ATK\win32\build\msvc6\ATK.dsw"_ (**Obsolete**) 
 
The library components that are built include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**mleatk.lib**_ | _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern Studio ATK (Release) 
_**mleatkd.lib**_ |  _"%MLE_ROOT%\lib64\rehearsal"_ | Magic Lantern Studio ATK (Debug)
