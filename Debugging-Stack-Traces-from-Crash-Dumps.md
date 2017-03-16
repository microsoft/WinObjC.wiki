# Debugging Stack Traces from Crash Dumps

On windows, you can configure your system to automatically collect crash dumps of your applications and use Visual Studio or WinDBG to debug them.

<a name="collectingCrashDumpsAnchor"></a>
## Collecting Crash Dumps

### Configuring Windows Error Reporting

Windows Error Reporting (WER) can be configured to collect full dumps from application crashes, and store them locally on your machine. Since this feature is not enabled by default, its activation requires administrator privileges. Follow the steps below to configure it.

1. Open the **Registry Editor** by typing “**regedit**” (1) in the **Start Menu** and pressing **Enter**.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/regedit.png)


2. **Navigate** to the **Windows Error Reporting** (1) key under **HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting**.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/windows_error_reporting_key.png)

3. If it’s not present already, add the **LocalDumps** key by **right-clicking** (1) on the Windows Error Reporting key and selecting **New** (2) > **Key** (3).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/new_reg_key.png)

4. Name the key **LocalDumps** (1) and press **Enter**.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/local_dumps_key.png)

5. Following the same steps, create another new key for your application under the **LocalDumps** key. For example, **HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\Windows Error Reporting\LocalDumps\MyApplication.exe** (1).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/my_application_key.png)

6. Under the **MyApplication.exe** key, add the values on the table below by **right-clicking** on the right pane of the Registry Editor and selecting **New** (1) followed by the corresponding **value type** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/new_reg_values.png)

  _Table 1: Registry Values for Collecting Crash Dumps_<br>

  | Value | Description | Type | Value Data |
  | :---: |:---| :---:| :---: |
  | **DumpFolder** | The path where the dump files are going to be stored. | Expandable String Value (REG_EXPAND_SZ) | %LOCALAPPDATA%\CrashDumps |
  | **DumpCount** | The maximum number of dump files in the folder. When the maximum value is exceeded, the oldest dump file in the folder will be replaced with the new dump file. | DWORD (32-bit) Value (REG_DWORD) | 10 |
  | **DumpType** | 0: Custom dump<br>1: Mini dump<br>2: Full dump | DWORD (32-bit) Value (REG_DWORD) | 2 |
  | **CustomDumpFlags** | The custom dump options to be used. This value is used only when DumpType is set to 0. | DWORD (32-bit) Value (REG_DWORD) | 0 |

7. Once you have created the above values, **right-click** (1) on them and select **Modify** (2) to set their value data, still according to the table of the previous step.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/modify_reg_key.png)

8. Enter the corresponding **value data** (1) for each value, selecting its **Base** (2) if necessary, and click **OK** (3).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/modify_value_data.png)

Once you’re done, you should have the keys and values below:

![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/local_dumps_values.png)

Your system should now collect crash dumps for your application whenever it crashes. For more information on the process above, check the Windows Dev Center [Collecting User-Mode Dumps](https://msdn.microsoft.com/en-us/library/windows/desktop/bb787181(v=vs.85).aspx) documentation.

### Configuring your Visual Studio Solution

<a name="removingSpacesAnchor"></a>
#### Removing Spaces from the Application Executable Name

To properly generate and debug the crash dump files, your application executable name must not contain any spaces. To change your executable name:

1. **Right-click on your project** (1) in Visual Studio and select **Properties** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/project_properties.png)

2. In the Properties Window, select **General** (1) under **Configuration Properties** (2) in the left menu and change the **Target Name** (3) field, which corresponds to your executable name.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/target_name.png)

If you changed your executable name, don’t forget to rebuild your app with the new settings.

#### Setting the Debug Information Option

For the crash dump files to be fully generated, your project Debug Information option must be enabled.

1. **Right-click on your project** (1) in Visual Studio and select **Properties** (2). 

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/project_properties.png)

2. In the Properties Window, select **General** (1) under **Clang** (2) in the left menu and change the **Debug Information** field to “**Yes (-g)**” (3) if it’s not already enabled. 

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/debug_information.png)

If you changed the Debug Information field, don’t forget to rebuild your app with the new settings.

## Using Visual Studio to Debug Crash Dumps

You can open a crash dump in Visual Studio to debug it.

1. **Open Visual Studio**.
2. **Drag and drop your crash dump** (.dmp) file into Visual Studio to open it. It should be under **%LOCALAPPDATA%\CrashDumps**, where %LOCALAPPDATA% usually corresponds to C:\Users\user\AppData\Local.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/crash_dump_vs.png)

3. **Click** on **Set symbol paths** (1).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/symbol_paths_vs.png)

4. Under **Debugging** (1) > **Symbols** (2), **check** the **Microsoft Symbol Servers** (3).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/ms_symbol_server.png)

5. **Click** on the **new symbol file location button** (1), and **add the path to your application symbols** (2). If you created your app under the samples folder of the SDK, your path would be c:\winobjc\samples\MyApplication\Debug\MyApplication. Then, **click OK** (3).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/application_symbols_vs.png)

6. **Click** on **Debug with Native Only** (1) to start debugging the crash dump.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/debug_crash_dump.png)

7. When an exception is thrown, Visual Studio will give you a warning. **Click Break** (1) to start debugging.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/vs_exception_warning.png)

8. When execution stops, you’ll be able to see variables in the **Locals window** (1), the assembly code in the **Disassembly window** (2) and the call stack in the **Call Stack window** (3). When possible, Visual Studio will also open the source file that originated the function calls on the stack when you double-click on them in the call stack window. You’ll see a **marker** (4) where execution is currently stopped.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/crash_dump_debugging.png)

9. You can now debug your crash dump with the usual Visual Studio debugging functionalities. For more information, check out the [Debugging in Visual Studio](https://msdn.microsoft.com/en-us/library/sc65sadd.aspx) documentation on the Microsoft Developer Network.

## Using WinDBG to Debug Crash Dumps

### Installing WinDbg

If you prefer, you can also use WinDbg to debug a crash dump. It’s a debugger that is part of the Windows Debugging Tools, which you can download using the [Get Debugging Tools for Windows (WinDbg) (from the SDK)](https://go.microsoft.com/fwlink/p/?LinkId=536682) link, under the “**Get debugging tools**” section of the [Download the WDK, WinDbg, and associated tools](https://developer.microsoft.com/en-us/windows/hardware/windows-driver-kit) page from the Hardware Dev Center.

### Using WinDbg

1. Open Windbg by typing “**windbg**” (1) in the **Start menu** and pressing **Enter**.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/windbg.png)

2. **Drag and drop your crash dump** (.dmp) file into the WinDbg window to open it. It should be under **%LOCALAPPDATA%\CrashDumps**, where %LOCALAPPDATA% usually corresponds to C:\Users\user\AppData\Local.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/crash_dump_windbg.png)

3. Set your application executable file search path by entering the **.exepath+** (1) command followed by the path to your application executable. If you created your app under the samples folder of the SDK, your path would be c:\winobjc\samples\MyApplication\Debug\MyApplication.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/exepath_command.png)

4. Add the Microsoft public symbol server to your symbol path by entering the **.sympathy+ srv*https://msdl.microsoft.com/download/symbols** (1) command.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/ms_public_symbol_server.png)

5. Add your application symbols to your symbol path by entering the **.sympathy+** (1) command followed by the path to your application symbols. If you created your app under the samples folder of the SDK, your path would be c:\winobjc\samples\MyApplication\Debug\MyApplication.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/app_symbols.png)

6. Set the exception context by entering the **.ecxr** (1) command, allowing the stack walk to work properly. Note that, when possible, WinDbg will automatically open the source file and **point to the code line that originated the exception** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/ecxr_command.png)

7. Display the stack frame by entering the **k** (1) command.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging-Crash-Dumps/k_command.png)

8. You should now be able to explore your crash dump stack frame. Try out the **!analyze -v** command, which displays information about the current exception or bug check, or check out the [Debugger Reference](https://msdn.microsoft.com/en-us/library/windows/hardware/ff540574(v=vs.85).aspx) on the Hardware Dev Center for more commands.

## Additional Reading

Want a deeper dive into what the debugging tools for Windows can do? Check out:
* The [Crash dump analysis using the Windows debuggers (WinDbg)](https://msdn.microsoft.com/en-us/library/windows/hardware/ff539316(v=vs.85).aspx) documentation for more information on debugging crash dumps with WinDbg.
* The [Debugging a UWP app using WinDbg](https://msdn.microsoft.com/en-us/library/windows/hardware/mt757092(v=vs.85).aspx) documentation to learn how to debug a running UWP with WinDbg.
* The [Debugging Tools for Windows](https://msdn.microsoft.com/en-us/library/windows/hardware/ff551063(v=vs.85).aspx) documentation for an overview of all the tools available.
* The [Debugger Operation](https://msdn.microsoft.com/en-us/library/windows/hardware/hh406271(v=vs.85).aspx) documentation for details on how to use the different debugging tools for Windows.
* The [Debugging Techniques](https://msdn.microsoft.com/en-us/library/windows/hardware/ff541398(v=vs.85).aspx) documentation for information on standard and specialized debugging techniques for Windows.

## Known Issues
* Having a space in your application executable name will prevent you from generating and debugging crash dumps properly. To rename your application executable, check [Removing Spaces](#removingSpacesAnchor) section of this page.
* Updating your Operating system may reset the registry keys enabling the collection of crash dumps. If so, re-create the registry keys according to the [Collecting Crash Dumps](#collectingCrashDumpsAnchor) section of this page.
* When using WinDbg, you might receive errors stating that some symbols files could not be found, even after setting the symbol paths for your application and the Microsoft public symbol servers. That’s because some symbols are internal to Microsoft and are not publicly available.
