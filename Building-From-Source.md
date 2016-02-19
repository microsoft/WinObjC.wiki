# Building From Source
If you'd like to build the SDK from source, you can use the following process:

1. Install **Visual Studio**
2. Download and install **Git LFS**
  1. Download and run the Git LFS installer from the [Git LFS website](https://git-lfs.github.com/)
  2. Install the Git command line extension with the command below. In case of errors, check the next section below for known issues about the Git LFS installer.

      `git lfs install`
3. Clone the repo

    `git clone https://github.com/Microsoft/WinObjC`
3. Navigate into the **build** directory of the repo and double-click on **build.sln** to open the project solution in Visual Studio.
4. Set the build type to be **Release** and the platform to be **x86**.
5. Right-click on the solution and select build.
6. Set the build type to be **Release** and the platform to be **ARM**.
7. Right-click on the solution and select build.
8. In the **build** directory of the repo, double-click on **Package.sln** to open the project solution in Visual Studio.
9. Set the build type to be **Release** and the platform to be **All**.
10. Right-click on the solution and select build.
11. The SDK, **winobjc.zip**, will be created in the *build/SDKPackage/Release* directory.

**Note:** You can build the SDK directly from the **Package.sln** solution, skipping the steps 3-7 above, but the build process will take longer.

## Git LFS Installer Known Issues
1. When you run the Git LFS installer, if you choose to change the default installation folder, it’s possible for the **git-lfs.exe** executable to be installed on your **Desktop** and not under the path you selected (the **git-lfs-uninstaller.exe** executable, however, should be automatically installed in the right folder). To fix this, simply copy and paste the **git-lfs.exe** executable from your **Desktop** to the folder you chose for the installation.
2. When trying to install the Git command line extension with the `git lfs install` command, it’s possible you get the error `git: 'lfs' is not a git command. See 'git --help'`.That’s because the Git LFS installer did not automatically update the **Path** system environment variable to include the path of the Git LFS executable git-lfs.exe. Choose one of the 2 options below to solve this: 
  * Option 1: copy and paste the **git-lfs.exe** executable in Git’s bin directory, usually under *C:\Program Files\Git\bin*.
  * Option 2: if you don’t want to have the git-lfs.exe executable under Git’s bin directory, you can edit the **Path** system environment variable to include git-lfs.exe’s folder location.
    1. Click on the **Start icon** and type **System**
    2. Click on **System**
    3. Click the **Advanced System Settings** link in the left column
    4.  In the **System Properties** window, click on the **Advanced** tab, then click the **Environment Variables** button near the bottom of that tab
    5. In the **Environment Variables** window, highlight the **Path** variable in the **System variables** section and click the **Edit** button. 
    6. Click the **New** button and type the full path of your git-lfs.exe executable
    7. Click **OK** to close the **Edit environment variables** and **Environment Variables** window

