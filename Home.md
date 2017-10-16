## Welcome to the Willie wiki!

Willie is a Windows application that makes it easy to tunnel internet traffic over SSH.

![Willie main window](https://github.com/t3knoid/Willie/blob/master/_screenshots/willie_main.png?raw=true)

## Background
Tunnelling over SSH can be done manually using an application such as Putty (https://www.ocf.berkeley.edu/~xuanluo/sshproxywin.html). Using Willie makes this process less cumbersome. Willie is written in C# using Visual Studio 2013. It uses the SSH.NET library (https://github.com/sshnet/SSH.NET) to perform all the heavy lifting.

## Downloads
Get latest installer [here](https://github.com/t3knoid/Willie/blob/80cb473d097b2ab3f210721e0f409e4e919511f7/Installer/bin/Release/Installer.msi?raw=true)

## Building Basics
You will need Visual Studio if you want to modify Willie's code. You can use [Visual Studio Community Edition](https://www.visualstudio.com/downloads/) to open the project. Willie is also dependent on .NET Framework 4.5.2.

## Installer
The installer uses [Wix](http://wixtoolset.org/releases/). Make sure to download Wix and the appropriate Wix Visual Studio extension before trying to build the installer project.
