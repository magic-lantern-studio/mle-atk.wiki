An installer project is available for generating MSI packages for the Windows platform.

* **mleatk_wix_package**: WIX project used to build Authoring Toolkit MSI packages for Release and Debug library artifacts

# WIX Project for MSI Packages

This is the preferred way to build the MSI packages for the Magic Lantern Authoring Toolkit libraries.

## Build mleatk Release Package

Select the **Release** configuration in Visual Studio 2022 ATK Solution. Build the package by right-clicking on the _mleatk_wix_package_ Visual Studio 2022 project and selecting **Build**. The mleatk Release library will be built and the artifacts will be placed into the MSI package.

The Release **mleatk_wix_package.msi** file will be found in the _%MLE_HOME%\ATK\win32\build\msvc17\mleatk_wix_package\bin\x64\Release\en-US_ directory.

### Install mleatk Release Package

TBD

## Build mleatk Debug Package

Select the **Debug** configuration in Visual Studio 2022 ATK Solution. Build the package by right-clicking on the _mleatk_wix_package_ Visual Studio 2022 project and selecting **Build**. The mleatk Debug library will be built and the artifacts will be placed into the MSI package.

The Debug **mleatk_wix_package.msi** file will be found in the _%MLE_HOME%\ATK\win32\build\msvc17\mleatk_wix_package\bin\x64\Debug\en-US_ directory.

### Install mleatk Debug Package

TBD
