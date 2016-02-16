# FAQ
Here are answers to some of the most common questions we receive. This FAQ is a work in progress and will continue to be updated and expanded..

### How do I enable syntax highlighting for Objective-C in Visual Studio?
To enable Objective-C syntax highlighting in Visual Studio, navigate to *bin/* and double click *objc-syntax-highlighting*.


### How can I use a VM on a Mac to develop a single codebase simultaneously in Visual Studio and Xcode?
If you're using the iOS bridge on a Virtual Machine on a Mac, you can easily set up a cross-platform development environment by storing your codebase in a shared folder that is accessible from both the Windows 10 and OS X side. With this approach, you can run Xcode and Visual Studio side by side. To get started, download an evaluation virtual machine for your preferred virtualization environment [from our website](https://dev.windows.com/en-us/bridges/ios#vms).

**Note:** By default, Visual Studio will not register an app with the system if its files are on a network drive, and since folders shared with the Mac host machine in a virtual Windows 10 environment are treated as network drives, we have to change a few settings to get Visual Studio to build and run.

The easiest way to do this is to override the project's output directory. Right click on the project and change the output directory to `$(Temp)\$(MSBuildProjectName)\bin\$(Configuration)`, where Temp is an environment variable pointing to your Temp directory.

![](https://github.com/Microsoft/WinObjC/wiki/images/outputdirectory.jpg)

### What about accessibility?
At present, the Windows Bridge for iOS is still in development and does not yet support all the accessibility features your app might use in iOS. Accessibility is extremely important and we are working hard to ensure that future releases include this vital support. We appreciate your patience.