# Improved Objective-C Language Support – Alpha Release

As of release 0.1.160621, you can take a sneak peek at an early version of new features for Objective-C language support. The bridge now includes an Alpha release enabling the additional features in the form of a pkgdef file. As this is an Alpha release, there are some known issues and the possibility of new bugs being found during testing. If you come across a new bug, please let us know by filing a new issue.
The new features enabled by this Alpha release include:
* Proper syntax highlighting for NSStrings
* Navigation Bar in the editor
* No incorrect error flagging in Objective-C .h files
* Comment & Uncomment selection commands (Ctrl+K+C and Ctrl+K+U)
* Partial support for the “Peek Definition”, “Go To Declaration”, “Go To Definition”, “Find All References”, “View Call Hierarchy” and “Toggle Header/ Code File” right click commands

Please try them out! To enable them, follow the steps below to install the pkgdef file:

1. Navigate to the **bin** folder (1) of the Windows Bridge for IOS SDK and locate the **VC_Pkg_Core_Registration_ObjC.pkgdef** (2) file.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Lang Support Alpha Release/pkgdef_file_location.bmp)

2. Move or Copy and Paste the **VC_Pkg_Core_Registration_ObjC.pkgdef** (1) file to the **%VSInstallDir%\Common7\IDE\Extensions** (2) directory, where %VSInstallDir% is your Visual Studio installation directory. It usually is C:\Program Files (x86)\Microsoft Visual Studio 14.0.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Lang Support Alpha Release/vs_extension_folder.bmp)

3. Open the **Start menu** (1).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Lang Support Alpha Release/start_menu.bmp)

4. On the Start menu, type **developer** (1). This will bring a list of installed apps that match your search pattern.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Lang Support Alpha Release/start_menu_dev_cmd.bmp)

5. Right-click on the **Developer Command Prompt for VS2015** (1).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Lang Support Alpha Release/dev_cmd_right_click.bmp)

6. Click on **Run as administrator** (1).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Lang Support Alpha Release/dev_cmd_run_as_admin.bmp)

7. If you get prompted to allow the app to make changes, Click **Yes** (1).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Lang Support Alpha Release/dev_cmd_allow_changes.bmp)

8. Enter the command **devenv /setup** (1) in the Visual Studio developer command prompt, and press **Enter** to run it. Note that the command can take around a minute to complete.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Lang Support Alpha Release/dev_cmd_devenv_setup.bmp) 

9. Restart Visual Studio to enable the new features.

If you want to disable the features, just remove the VC_Pkg_Core_Registration_ObjC.pkgdef file from the %VSInstallDir%\Common7\IDE\Extensions directory and re-run the devenv /setup command from the Visual Studio developer command prompt, as explained on the steps 3-7 above.

## Known Issues
* The right click commands in the editor, like “Peek Definition”, “Go To Declaration”, “Go To Definition”, “Find All References”, “View Call Hierarchy” and “Toggle Header/ Code File” (among others) are only partially supported and might not work.
