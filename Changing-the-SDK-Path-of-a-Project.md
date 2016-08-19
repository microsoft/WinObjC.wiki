#Changing the SDK Path of a Project

While working on your app, you might want to build & run your project with different versions of the bridge SDK. To do so, change the path of your project SDK as explained below:

1. In Visual Studio, **right-click on your project** (1) and select **Unload Project** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Changing the SDK Path/unload_project.png)
  
2. Next, **right-click on your project** (1) and select **Edit myProject.vcxproj** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Changing the SDK Path/edit_vcxproj.png)
  
3. Find the **WINOBJC_SDK_ROOT** (1) element in the vcxproj file.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Changing the SDK Path/winobjc_sdk_root_element.png)

4. **Change** (1) the WINOBJC_SDK_ROOT element value to the path of the SDK that you want to use to build & run your project.

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Changing the SDK Path/sdk_root_custom_path.png)

5. Save your changes by pressing **Ctrl + s**.
6. **Right-click on your project** (1) and select **Reload Project** (2).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Changing the SDK Path/reload_project.png)

7. If you're prompted to close the vcxproj file before reloading the project, click **Yes** (1).

  ![](https://github.com/Microsoft/WinObjC/wiki/images/Changing the SDK Path/confirm_reload_project.png)

That's it! Now, when you build & run your application, the new SDK path will be used.