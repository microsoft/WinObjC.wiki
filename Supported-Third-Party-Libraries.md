# Supported Third-Party Libraries
As many iOS apps make use of third-party libraries and SDKs, we're working to make sure some of the most popular ones work with the iOS bridge so your app can continue to use them on Windows 10. Below is an in-progress, partial list of third-party libraries and their respective statuses with the iOS bridge.

## Supported
**[SBJSON](https://github.com/stig/json-framework)**: [Usage sample](https://github.com/Microsoft/WinObjC-Samples/tree/develop/ThirdParty/SBJsonSample) is available in [WinObjC-Samples repository](https://github.com/Microsoft/WinObjC-Samples).

**[OAuthConsumer](https://github.com/couchbaselabs/ios-oauthconsumer)**: OAuthConsumer is **supported** by existing WinObjC APIs.

## Partially supported

**[Bolts](https://github.com/BoltsFramework/Bolts-ObjC)**: The Bolts library is partially supported. 
- Background threading is supported by existing WinObjC APIs. A [usage sample](https://github.com/Microsoft/WinObjC-Samples/tree/develop/ThirdParty/Bolts/BoltsInClasspath) is available on the [WinObjC-samples repository](https://github.com/Microsoft/WinObjC-Samples).
- App Links is not presently supported.

**[Facebook iOS SDK](https://github.com/facebook/facebook-ios-sdk)**: The Facebook iOS SDK is partially supported. Basic scenarios work, including login. This SDK is a top priority for the iOS bridge team and more functionality will be added in the coming weeks and months. More information coming soon.

**[AFNetworking](https://github.com/AFNetworking/AFNetworking)**: AFNetworking v2 is currently partially supported. More information coming soon.

**[JSONKit](https://github.com/johnezang/JSONKit)**: JSONKit is partially supported. More information coming soon.

**[OpenAL](http://openal.org)**: OpenAL is partially supported. More information coming soon.

**[OpenUDID](https://github.com/ylechelle/OpenUDID)**: OpenUDID is partially supported. More information coming soon.

**[Reachability](https://developer.apple.com/library/prerelease/content/samplecode/Reachability/Introduction/Intro.html)**:
Apple's Reachability framework is partially supported. The UI in the sample app does not work, but Reachability's main functionality does.

## Not presently supported
**KeyChainItemWrapper**: The [GitHub](https://github.com/baptistefetet/KeychainItemWrapper) KeyChainItemWrapper code is **supported** by WinObjC APIs. It is, however, specific to iOS' KeyChain implementation, not to Windows' Protected Storage.

**[GTMLogger](https://github.com/google/google-toolbox-for-mac)**: GTMLogger is dependent upon the Apple System Log, which is a component of the iOS/Mac ecosystem. See [WinObjC Issue #102](https://github.com/Microsoft/WinObjC/issues/102).

**[CocoaLumberjack](https://github.com/CocoaLumberjack/CocoaLumberjack)**: CocoaLumberjack 2.4.0 is dependent upon the Apple System Log, which is a component of the iOS/Mac ecosystem. See [WinObjC Issue #102](https://github.com/Microsoft/WinObjC/issues/102).

## Not supported
We do not presently support any proprietary, closed-source iOS-specific libraries.