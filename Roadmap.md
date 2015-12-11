# Roadmap
Here are the high-level objectives for our team over the next few months.

## Building out our iOS API support
We're adding APIs and fixing bugs with every release. Here are some of our highest priorities at the moment. If you think we should be focusing on something not mentioned here, [file an issue](https://github.com/Microsoft/WinObjC/issues/new) and let us know!
- [x] KVO/KVC
- [x] GLKit
- [ ] Improved OpenGL support
- [ ] Improved UIKit support
  - [ ] Mapping iOS controls to Windows 10 controls
  - [ ] Improved accessibility support
- [ ] Improved CoreFoundation support
  - [ ] Location Services
  - [ ] Missing collections
  - [ ] NSUserDefaults
- [ ] Support for popular iOS third-party frameworks
  - [ ] Cocos2D
  - [ ] AFNetworking
  - [ ] Facebook SDK
- [ ] Improved support for system frameworks
  - [ ] StoreKit
  - [ ] EventKit
  - [ ] AddressBook

## Making it easier to get started
We know – the barrier to entry to getting started with the bridge is too high. Here's what we're working on to make it easier.
- [x] New [project website](https://dev.windows.com/bridges/ios)
- [x] New project Wiki on GitHub
- [x] Useful, standardized source code annotations
- [x] Publish coding conventions and standards
- [x] [Downloadable evaluation virtual machines](https://dev.windows.com/en-us/bridges/ios#vms), so you can try out the bridge using the virtualization environment of your choice
- [ ] Automatic app analysis tool, so you can see how much of your app is compatible with the bridge
- [ ] API availability browsing, so you can see exactly what the bridge supports
- [ ] Improved documentation, samples and tutorials

## Improving our tooling and developer experience
- [x] Preliminary Storyboard support
- [x] Preliminary XIB support
- [x] AutoLayout support
- [x] Syntax highlighting
- [ ] Improved Storyboard support
- [ ] Improved XIB support
- [ ] Objective-C annotations in Visual Studio

## Improving our Objective-C compiler and runtime
- [ ] ARM support (currently x86 only)
- [ ] Compiler optimization support