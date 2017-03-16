#Creating and Linking Against C++ Static Libraries

Follow the instructions below to have your Objective-C application project link against a C++ static library.

## Creating C++ Static Libraries

1. In Visual Studio, **right-click** (1) on your **solution** and select **Add** (2) -> **New Project...** (3).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/new_project.png)

2. Under **Installed** (1) -> **Visual C++** (2) -> **Windows** (3) -> **Universal** (4), select **Static Library (Universal Windows)** (5).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/new_static_lib.png)

3. **Name** (1) your library project and click **OK** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/my_lib.png)

4. When you're prompted to choose the platform version of your app, choose **Windows 10 Anniversary Edition (10.0, Build 14393)** (2) as the target version and **Windows 10 (10.0, Build 10586)** (1) as the minimum version. Note that the library target and minimum versions must be the same as the ones of your project that will link against the library.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/platform_version.png)

Now that the library project has been added to your solution, you can edit it to add the functionality you need for your application. Once you're done, follow the steps below to link your Objective-C project against it.

## Linking Objective-C projects to C++ Static Libraries

1. In Visual Studio, under your Objective-C project node that will be using the library, right-click on **References** (1) and select **Add Reference...** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/references.png)

2. Under **Projects** (1) -> **Solution** (2), check **your library** (3) and click **OK** (4). Note that if the library target and min versions do not match the ones of your project, you will get the Visual Studio error message **Index (zero based) must be greater than or equal to zero and less than the size of the argument list** when clicking on OK . To fix it, change the target and min version of either your library or your project so they match by **right-clicking** on them, selecting **Properties->Configuration Properties->General** and editing the **Target Platform Version** and **Target Platform Min. Version** fields.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/my_lib_reference.png)

3. **Right-click** (1) on your Objective-C project and select **Properties** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/properties.png)

4. Select **Paths** (3) under **Configuration Properties** (1) -> **Clang** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/paths.png)

5. Add **$(SolutionDir)\MyLib** (1) to **User Include Paths**, where MyLib is the name of your library project. Add this path to all configurations of your project, by selecting each **Configuration** (2) and re-adding the same path. When you're done, click **OK** (3).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/user_include_paths.png)

6. For each source file that will use the library, **right-click** (1) on it, select **Rename** (2) and change the file extension to **.mm** so that it is compiled as Objective-C++.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/rename.png)

That's it! You should now be able to include your C++ library in your .mm files using the **include directive with double quotes** (1) and **call its C++ functions** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Creating-and-Linking-Against-Cpp-Static-Libraries/my_lib_include.png)