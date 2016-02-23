# Roadmap
We're adding APIs and fixing bugs with every release. Here are some of our highest priorities at the moment. If you think we should be focusing on something not mentioned here, [file an issue](https://github.com/Microsoft/WinObjC/issues/new) and let us know!

## Building out our iOS API support
- [ ] Improved UIKit support
  - [x] Add support for NSTextStorage
  - [x] Update iOS controls to match Windows 10 designs
  - [ ] NSParagraphStyle
  - [ ] UIViewControllerContextTransitioning
  - [ ] UIPageViewController
  - [ ] Improved NSString
  - [ ] Improved accessibility support
- [ ] Improved Foundation/CoreFoundation support
  - [ ] Apple CF
  - [ ] Improved NSValue
  - [ ] NSProgress
  - [ ] NSDataDetector
  - [ ] NSTextCheckingResult
  - [ ] NSComparisonPredicate
  - [ ] NSTextCheckingResult
  - [ ] NSPredicate
  - [ ] NSExpression
  - [ ] NSUserDefaults
  - [ ] CFURLCreateStringByReplacingPercentEscapes
  - [ ] CFURLCopyPath
  - [ ] CFStringGetFastestEncoding
  - [ ] CFURLCreateStringByReplacingPercentEscapesUsingEncoding
  - [ ] CFAllocator
- [ ] Improved CoreText support
  - [ ] CTFontCopyName
  - [ ] CTFontGetUnderlineThickness
  - [ ] CTLineGetOffsetForStringIndex
  - [ ] CTRunGetTypographicBounds
  - [ ] CTRunGetStringRange
- [ ] Improved OpenGL/OpenGLES support
  - [ ] glDeleteVertexArraysOES
  - [ ] glGenVertexArraysOES
  - [ ] glBindVertexArrayOES
  - [ ] Add support for EAGLContext multiThreaded property
- [ ] Improved Security support
  - [x] Add support for SecRandomCopyBytes
  - [ ] Randomization APIs
  - [ ] Certificate, key and trust services APIs
- [ ] Improved CoreAnimation support
  - [ ] CAEmitterCell
  - [ ] CAAnimationGroup
  - [ ] CAKeyframeAnimation
- [ ] Support for popular iOS third-party frameworks
  - [ ] Cocos2D
  - [ ] AFNetworking
  - [ ] Facebook SDK
  - [ ] OpenAL
- [ ] Improved support for system frameworks
  - [ ] StoreKit
  - [ ] EventKit
  - [ ] Accounts
  - [ ] MobileCoreServices

## Making it easier to get started
- [x] New [project website](https://dev.windows.com/bridges/ios)
- [x] Publish [coding conventions and standards](https://github.com/Microsoft/WinObjC/wiki/How-to-Contribute)
- [x] [Downloadable evaluation virtual machines](https://dev.windows.com/en-us/bridges/ios#vms), so you can try out the bridge using the virtualization environment of your choice
- [ ] Web-based app analysis tool, so you can get an estimate of how much of your app is compatible with the bridge
- [ ] API availability browsing, so you can see exactly what the bridge supports
- [ ] Improved documentation, samples and tutorials

## Improving our tooling and developer experience
- [x] Preliminary Storyboard support
- [x] Preliminary XIB support
- [x] AutoLayout support
- [x] Syntax highlighting
- [ ] Improved Storyboard/XIB support
  - [ ] Handle Storyboards in Xib2Nib
  - [ ] Enhanced error reporting
- [ ] Objective-C annotations in Visual Studio

## Improving our Objective-C compiler and runtime
- [x] Adding support for GNUStep libobjc2 to replace current Objective-C runtime
- [x] ARM support
- [x] Compiler optimization support
