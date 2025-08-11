An installer project is available for generating MSI packages for the Windows platform.

* **mleatk_wix_package**: WIX project used to build Authoring Toolkit MSI packages for Release and Debug library artifacts

# WIX Project for MSI Packages

This is the preferred way to build the MSI packages for the Magic Lantern Runtime Engine libraries.

## Build mleatk Release Package

Select the **Release** configuration in Visual Studio 2022 ATK Solution. Build the package by right-clicking on the _mleatk_wix_package_ Visual Studio 2022 project and selecting **Build**. The mleatk Release library will be built and the artifacts will be placed into the MSI package.

The Release **mleatk_wix_package.msi** file will be found in the %MLE_HOME%\ATK\win32\build\msvc17\mleatk_wix_package\bin\x64\Release\en-US directory.

### Install mleatk Release Package

TBD