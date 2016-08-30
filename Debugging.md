# Debugging

## Overview

As of the 160407 release, the bridge offers improved Objective-C debugging with Visual Studio 2015 Update 3. The new debugging features are available in the debugger Locals and Watch windows, and they include:
* Breakpoints and stepping into, over and out of statements
* Objects expansion and inspection in the debugger Locals and Watch windows, with ivars visualization
* Support for the description and debugDescription methods in the debugger Locals and Watch windows
* Native visualizers for the NSNumber, NSString, NSArray and NSDictionary classes in the debugger Locals and Watch windows
* Ivars expression evaluation on the Watch window with arrow notation: myObject->myIvar
* Current selector display in the Locals window
* Objective-C language display in the Call Stack window

## Setup Required

To enable the new features, you’ll need:

1. Visual Studio 2015 Update 3, available [here](https://developer.microsoft.com/en-us/windows/downloads).
2. The syntax highlighting Visual Studio extension, under **bin/objc-syntax-highlighting** in the SDK folder. Double click on it and follow the installation wizard to enable it.
3. Symbols loading from the Microsoft Symbol Server. To enable it, follow the steps below. Please note that the files downloaded contain third party materials licensed under their terms in the [Symbols Third Party Notices and Licenses](https://github.com/Microsoft/WinObjC/wiki/Debugging/_edit#symbols-third-party-notices-and-licenses) section. 

  a. In Visual Studio, go to the **Tools** menu (1) and the **Options…** submenu (2).
	
  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/tools_menu.png)
	
  b. On the left menu of the Options window, expand the **Debugging** section (1), select the **Symbols** subsection (2) and check the **Microsoft Symbols Server** checkbox (3).
	
  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/symbols_options.png)
	
  c. Click **OK** (1) on the warning window that appears. It warns you that the debugging performance may vary since the symbols are loaded from an external server. Note that the debugging section will take a while to launch the first time after enabling symbols loading, since all the symbols will be downloaded. However, the debugging performance should improve on subsequent launches of your app.
	
  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/symbols_warning.png)
	
  d. Click **OK** (1) on the Options window to finish enabling the symbols loading.
	
  ![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/symbols_options_confirmation.png)
 
## Features Description

### Breakpoints

The bridge supports basic run-time debugging with breakpoints. To set a breakpoint, just click on the **left sidebar** (1) of the editor on the line that you want the execution of the application to pause. Once that’s done, re-run the application with debugging by pressing F5. When your breakpoint is hit, you can resume execution by clicking **Continue** (2) or, if you’d like to continue debugging, use the **Step Into** (3), **Step Over** (4) and **Step Out** (5) options.
 
![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/breakpoint.png)
 
### Current Selector and language display

While execution is paused debugging, you’ll notice that the **current selector** (1) is properly displayed in the **Locals window** (2). The **Objective-C and Objective-C++ languages** (3) are also properly recognized and displayed in the **Call Stack window** (4).

![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/current_selector_and_language.png)

### Objects expansion and inspection with ivars visualization

In the Locals and Watch windows, **objects from Objective-C classes can be expanded and inspected** (1), and their **ivars and properties with backing ivars can be visualized** (2).

![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/object_expansion.png)
 
### Description and debugDescription support

The description and debugDescription methods are supported by the Locals and Watch windows. You can evaluate them by **clicking on their corresponding refresh buttons** (1) when expanding an object, and their **result will be displayed in the Value column** (2).

![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/description_refresh.png)

![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/description_output.png)
 
### Native visualizers for NSNumber, NSString, NSArray and NSDictionary

The NSNumber, NSString, NSArray and NSDictionary classes are properly displayed in the Locals and Watch window with native visualizers.

![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/native_visualizers.png)
 
### Ivars expression evaluation on the Watch window with arrow notation

Besides being able to watch objects in the Watch window, you can also directly watch their ivars and properties backed by ivars by evaluating their expression with arrow notation. Note that dot notation (myObject.myProperty) and message expression evaluation ([myObject myProperty]) are not supported.

![](https://github.com/Microsoft/WinObjC/wiki/images/Debugging/ivars_watching.png)
 
## Known issues

* The description and debugDescription methods don’t work for ARM debugging
* The inspection and expansion of Objective-C properties without backing ivars does not work
* Undefined ivars in the Watch window remain undefined after they are defined when you continue debugging, even if you refresh the Watch window entry or create a new one. A present workaround is to only evaluate ivars in the Watch window once they are defined.

## Symbols Third Party Notices and Licenses

* [Windows Bridge for IOS license](https://github.com/Microsoft/WinObjC/blob/d9578b016df6cfc3822ff409904b69544a2a6ec6/license.txt)
* [Third party Notices for Windows Bridge for iOS](https://github.com/Microsoft/WinObjC/blob/d9578b016df6cfc3822ff409904b69544a2a6ec6/ThirdPartyNotices.txt)
* [Cassowary third party notices](https://github.com/Microsoft/WinObjC/blob/d9578b016df6cfc3822ff409904b69544a2a6ec6/deps/3rdparty/cassowary-0.60/ThirdPartyNotices.txt) and [Cassowary license](https://github.com/Microsoft/WinObjC/blob/d9578b016df6cfc3822ff409904b69544a2a6ec6/deps/3rdparty/cassowary-0.60/LICENSE)
* [Libdispatch license](https://github.com/Microsoft/WinObjC/blob/d9578b016df6cfc3822ff409904b69544a2a6ec6/deps/3rdparty/libdispatch/LICENSE)
* [Application Insights license](https://github.com/Microsoft/WinObjC/blob/d9578b016df6cfc3822ff409904b69544a2a6ec6/deps/3rdparty/AppInsights/LICENSE)
* [Libxml2legacy notice](https://github.com/Microsoft/WinObjC/blob/d9578b016df6cfc3822ff409904b69544a2a6ec6/deps/3rdparty/libxml2legacy/NOTICE)
* [Icu license](https://github.com/Microsoft/WinObjC/blob/d9578b016df6cfc3822ff409904b69544a2a6ec6/deps/3rdparty/icu/icu/license.html)
* [Iculegacy license](https://github.com/Microsoft/WinObjC/blob/d9578b016df6cfc3822ff409904b69544a2a6ec6/deps/3rdparty/iculegacy/license.html) 
