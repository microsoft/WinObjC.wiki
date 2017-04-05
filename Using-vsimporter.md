# Using vsimporter
The vsimporter tool enables you to import your Xcode project into a new Visual Studio Universal Windows Platform (UWP) app project with Objective-C support.

## Import your Xcode project
1. Make sure Chocolately is installed. See how to install the latest version [here](https://chocolatey.org/)
2. Get the latest version of **WinObjC.Tools**, the command line tools for WinObjC. Run the below command from **powershell** to get the latest version:
    
    ```
    choco upgrade winobjc-tools
    ```
    or if you want to use the latest **pre-release version**
    ```
    choco upgrade winobjc-tools --pre
    ```


    (more information about this command and its options can be found [here](https://chocolatey.org/docs/commands-upgrade))
3. From powershell, navigate to the directory containing your Xcode project (.xcodeproj); As an example:
     
    ```
    c:\winobjc\samples\WOCCatalog
    ```

4. Run **vsimporter.exe**
    
    ```
    c:\winobjc\samples\WOCCatalog> vsimporter.exe
    ```
5. A Visual Studio solution file is created in your current directory. Double click this file to open your project in Visual Studio.
6. Press **Ctrl-F5** to build your app and run it on your PC.

## Command line options for vsimporter

#### -alltargets
Process all targets at the path. Specifying schemes is unavailable with this option.  
_Default_: True (Enabled), unless individual targets are set with -target
#### -allschemes
Process all schemes at the path. Specifying targets is unavailable with this option.  
_Default_: True (Enabled), unless individual schemes are set with -scheme
#### -configuration [ALL CONFIGURATIONS | Debug | Release]
Specify configuration(s) to add to the generated Visual Studio project.  
_Default_: ALL CONFIGURATIONS
#### -genpackaging=[0|1]
Disable/Enable the addition of a NuGetizer packaging project (.nuproj) to the solution. The generated packaging project is automatically set up to build a NuGet package from projects in your solution. This option is disabled by default. By setting -genpackaging or -genpackaging=1 to enable, a packaging project will be added whenever any non-app project is imported.  
_Default_: False (Disabled)
#### -genprojections
Generate a WinRT projections project that will create a WinMD library from the solution's ObjC code.  
_Default_: False (Disabled)
#### -help
Print full usage message
#### -interactive
Enable interactive mode. User will be prompted for options about the import.  
_Default_: False (Disabled)
#### -list
List the targets and configurations in the project.
#### -loglevel [debug | info | warning | error]
Set the level of detail to log.  
_Default_: warning
#### -project PATH
Specify path to the .xcodeproj to process
#### -scheme NAME
Specify scheme to process. This option is useful when the xcodeproj targets multiple platforms.
#### -target NAME
Specify target to process. For example, each project in the xcodeproj will register as individual targets. Run -list beforehand to see the available targets to choose from.
#### -templates PATH
Specify path to the vsimporter-templates directory (by default calculated from binary's location). Use this option if you are testing vsimporter from source.
#### -usage
Print brief usage message.
#### -version
Print the tool's version.
#### -workspace PATH
Specify path to the .xcworkspace to process.
#### -xcconfig FILE
Apply build settings defined in FILE as overrides.

## How vsimporter imports your Xcode project

vsimporter maps Xcode projects and targets to the closest Visual Studio equivalent. The approximation  of that mapping is listed below:

|        Xcode        |       Visual Studio Equivalent       |
| :-----------------: | :----------------------------------: |
|  Aggregate          |  Utility Project                     |
|  Bundle             |  Utility Project                     |
|  Framework          |  Static Library (Universal Windows)  |
|  iOS Application    |  App (Universal Windows)             |
|  Shared Headers     |  Shared Items Project                |
|  Static Library     |  Static Library (Universal Windows)  |
|  Workspace          |  Visual Studio Solution              |

Additionally, vsimporter can generate two other projects for your solution:
1. Windows Runtime Project - Creates a WinMD library from your ObjC code. See -genprojections above.
2. Packaging Project - Creates a NuGet package with the outputs of your projects. See -genpackaging above.

## Known issues with vsimporter
1. `–f-no-arc-objc` is not supported (`–f-no` is unsupported for any option, as this is normally interpreted by a clang driver). To work around the issue:
  * Right click on the relevant file in the Visual Studio solution explorer
  * Select **Properties**
  * Select  **clang**

      ![FileProperties1](https://github.com/Microsoft/WinObjC/wiki/images/Using-vsimporter/FileProperties1.png)
  * Set **Enable Objective-C ARC** to **No**

      ![FileProperties2](https://github.com/Microsoft/WinObjC/wiki/images/Using-vsimporter/FileProperties2.png)

2. Certain build stages are ignored (although they will be logged in the console window output):
  - Shell scripts
  - Header copy stage
  - Copy file stage
3.  Absolute paths in projects may be problematic, relative paths are preferable
4.  Windows Linker flags differ from OS X
5.  Framework search paths are ignored
6.  Custom build rules are ignored
7.  Data models and asset catalogs are not currently supported
8.  Xcode 8.0 changes the underlying markup of storyboard and XIB files, causing Xib2Nib to fail. The solution is to upgrade to the latest version of Xcode which does not trigger this issue
9.  Xib2Nib does not support all controls and nodes in storyboard and XIB files: If you're running into issues with storyboard or XIB files when importing your project, please let us known by opening an issue on GitHub and attaching your XIB file or storyboard so we can tell you what's blocking the import process