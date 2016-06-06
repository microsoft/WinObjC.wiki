# Roadmap
We're adding APIs and fixing bugs with every release. Here are some of our highest priorities at the moment. If you think we should be focusing on something not mentioned here, [file an issue](https://github.com/Microsoft/WinObjC/issues/new) and let us know!

## Building out our iOS API support
- [ ] Improved UIKit support
  - [x] Add support for NSTextStorage
  - [x] Update iOS controls to match Windows 10 designs
  - [x] UIPageViewController
  - [x] NSParagraphStyle
  - [x] UIViewControllerContextTransitioning
  - [x] Improved NSString
  - [ ] Improved accessibility support
- [x] Improved Foundation/CoreFoundation support
  - [x] Apple CF
  - [x] Improved NSValue
  - [x] NSProgress
  - [x] NSDataDetector
  - [x] NSTextCheckingResult
  - [x] NSComparisonPredicate
  - [x] NSTextCheckingResult
  - [x] NSPredicate
  - [x] NSExpression
  - [x] NSUserDefaults
  - [x] CFURLCreateStringByReplacingPercentEscapes
  - [x] CFURLCopyPath
  - [x] CFStringGetFastestEncoding
  - [x] CFURLCreateStringByReplacingPercentEscapesUsingEncoding
  - [x] CFAllocator
- [ ] Improved CoreText support
  - [x] CTFontCopyName
  - [x] CTLineGetOffsetForStringIndex
  - [x] CTRunGetTypographicBounds
  - [x] CTRunGetStringRange
  - [ ] CTFontGetUnderlineThickness
- [ ] Improved OpenGL/OpenGLES support
  - [x] glDeleteVertexArraysOES
  - [x] glGenVertexArraysOES
  - [x] glBindVertexArrayOES
  - [ ] Add support for EAGLContext multiThreaded property
- [x] Improved Security support
  - [x] Add support for SecRandomCopyBytes
  - [x] Randomization APIs
  - [x] Certificate, key and trust services APIs
- [ ] Improved CoreAnimation support
  - [x] CAEmitterCell
  - [x] CAAnimationGroup
  - [ ] CAKeyframeAnimation
- [ ] Support for popular iOS third-party frameworks
  - [x] OpenAL
  - [ ] Cocos2D
  - [ ] AFNetworking
  - [ ] Facebook SDK
- [ ] Improved support for system frameworks
  - [ ] StoreKit
  - [ ] EventKit
  - [ ] Accounts
  - [ ] MobileCoreServices

## Making it easier to get started
- [x] New [project website](https://dev.windows.com/bridges/ios)
- [x] Publish [coding conventions and standards](https://github.com/Microsoft/WinObjC/wiki/How-to-Contribute)
- [x] [Downloadable evaluation virtual machines](https://dev.windows.com/en-us/bridges/ios#vms), so you can try out the bridge using the virtualization environment of your choice
- [x] Improved documentation, samples and tutorials
- [ ] Web-based app analysis tool, so you can get an estimate of how much of your app is compatible with the bridge
- [ ] API availability browsing, so you can see exactly what the bridge supports

## Improving our tooling and developer experience
- [x] Improved Storyboard/XIB support
  - [x] Xib2Nib instrumentation
  - [x] Enhanced error reporting
- [ ] Objective-C annotations in Visual Studio
- [x] Improved debugging/logging

## Improving our Objective-C compiler and runtime
- [x] Adding support for GNUStep libobjc2 to replace current Objective-C runtime
- [x] ARM support
- [x] Compiler optimization support