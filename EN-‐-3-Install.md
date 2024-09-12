## Download release

1. Download the install package from [Releases](https://github.com/F1F88/sm-ext-log4sp/releases) (take care to select the appropriate version)

    **Release Notes**
    - sm1.11: Stable version for [sourcemod v1.11](https://www.sourcemod.net/downloads.php)
    - smlatest: the latest development version of [sourcemod v1.12](https://www.sourcemod.net/downloads.php?branch=dev)
    - linux: for all linux systems

        Smaller size, may encounter [bin/libstdc++.so.6: version 'GLIBCXX_3.4.20' not found](https://github.com/F1F88/sm-ext-log4sp/wiki/EN-%E2%80%90-1-FAQ#loading-the-log4sp-extension-failed) on older systems 

    - centos9: for CentOS Stream 9 systems

        It's a bit large, so if the linux version gives an error on startup and the OS doesn't have the required GLIBCXX dependencies, try this version

    - ubantu2404: for Ubantu 24.04 systems

        It's a bit large, so if the linux version gives an error on startup and the OS doesn't have the required GLIBCXX dependencies, try this version

2. The compressed package in the `"addons/sourcemod/extensions/log4sp.ext.so"` upload `"game/addons/sourcemod/extensions"` folder

3. Use `#include <log4sp>` in sp file to import header files, you can use log4sp.ext API (natives function)

## Compile it yourself

1. Reference [\<Build>](https://github.com/F1F88/sm-ext-log4sp/wiki/EN-%E2%80%90-2-Build) to compile log4sp

2. upload `"alliedmodders/sm-ext-log4sp/build/package/addons/sourcemod/extensions/log4sp.ext.so"` file to`"game/addons/sourcemod/extensions"` folder

3. Use `#include <log4sp>` in sp file to import header files, you can use log4sp.ext API (natives function)