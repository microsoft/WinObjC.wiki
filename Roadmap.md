# Roadmap
We're adding APIs and fixing bugs with every release. Here are some of our highest priorities at the moment. If you think we should be focusing on something not mentioned here, [file an issue](https://github.com/Microsoft/WinObjC/issues/new) and let us know!

## Building out our iOS API support
- [ ] Improved UIKit support
  - [ ] Improved accessibility support
  - [ ] [Transition UIKit controls to take advantage of XAML functionality](https://github.com/Microsoft/WinObjC/wiki/Migrating-UIKit-Controls-to-XAML)
- [ ] Improved Foundation/CoreFoundation support
  - [x] Integrate official Apple CoreFoundation
  - [x] KVO/KVC improvements
- [ ] Improved CoreText support
- [ ] Improved Security support
- [ ] Improved CoreAnimation support
- [x] Improved CoreGraphics support
- [ ] Support for popular iOS third-party frameworks
  - [ ] AFNetworking
  - [ ] Facebook SDK
  - [ ] Bolts
- [ ] Improved support for system frameworks

## Making it easier to get started
- [x] New [project website](https://dev.windows.com/bridges/ios)
- [x] Publish [coding conventions and standards](https://github.com/Microsoft/WinObjC/wiki/How-to-Contribute)
- [x] [Downloadable evaluation virtual machines](https://dev.windows.com/en-us/bridges/ios#vms), so you can try out the bridge using the virtualization environment of your choice
- [x] Improved documentation, samples and tutorials
- [x] Web-based app analysis tool, so you can get an estimate of how much of your app is compatible with the bridge
- [ ] API availability browsing, so you can see exactly what the bridge supports
- [x] NuGet Package Support

## Improving our tooling and developer experience
- [x] Improved Storyboard/XIB support
  - [x] Xib2Nib instrumentation
  - [x] Enhanced error reporting
- [x] Improved debugging/logging; object inspection and native visualization in Visual Studio
- [ ] Objective-C annotations in Visual Studio

## Improving our Objective-C compiler and runtime
- [x] Adding support for GNUStep libobjc2 to replace current Objective-C runtime
- [x] ARM support
- [x] Compiler optimization support
