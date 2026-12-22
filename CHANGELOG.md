# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [3.20.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.20.4) (2026-12-22)


### Bug Fixes

* remote taps inside React Native native-stack screens stay pressed on iOS 26

### [3.20.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.20.3) (2026-12-16)


### Bug Fixes

* crash when a web view outlives its navigation delegate
* ignore annotations and remote control events that don't name an agent

### [3.20.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.20.2) (2026-12-04)


### Bug Fixes

* redact UIView snapshots that copy redacted content, e.g. during React Native screen transitions

### [3.20.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.20.1) (2026-11-30)


### Bug Fixes

* stop() before start() no longer deregisters the device
* stop() calls its completion when registration is off

## [3.20.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.20.0) (2026-11-18)


### Features

* register Firebase installation IDs with `setPushToken:[CBIOPushToken firebaseInstallationId:]` and deprecate the APNS token method
* report the device's connection to Cobrowse through the delegate


### Bug Fixes

* crash and dead remote clicks in web views on iOS 26 and later
* draw the keyboard on iOS 27 with render method 4
* Drop support for CocoaPods. Use Swift Package Manager instead
* edge case where other SDKs tracking views missed web views
* races between the main thread and the snapshot compositing queue
* render a new frame when the session scale changes
* show the whole window of an iPad app running on a Mac, where it is on the display

### [3.19.8](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.19.8) (2026-10-21)


### Bug Fixes

* CBIORenderMethod 1, 2 and 3 have been removed. The SDK will fall back to the default render method if one of these values is used.
* crash from recording diagnostics off the main thread
* duplicate frame detection and local context detection on iOS 15
* iPhone duo annotation and render position bugs
* macOS full device remote control and annotations positioned incorrectly
* place SwiftUI views correctly in offset or moved windows
* rename Declaration to MarkerView
* Views rendered out of process are now always redacted (e.g. QLPreviewController, SFSafariViewController)

### [3.19.7](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.19.7) (2026-09-29)

### [3.19.6](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.19.6) (2026-09-29)


### Bug Fixes

* capture views whose layer contents change, such as Flutter's
* don't highlight a redacted view

### [3.19.5](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.19.5) (2026-09-24)

### [3.19.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.19.4) (2026-09-23)


### Bug Fixes

* keep Cobrowse's own windows out of the view hierarchy
* keep the highlight anchor out of the view tree
* keep the window scene reader out of the view tree
* measure view frames with one transform per window
* remove internal selector types from the public headers

### [3.19.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.19.3) (2026-09-07)


### Bug Fixes

* Introduce parallel compositor

### [3.19.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.19.2) (2026-08-28)


### Bug Fixes

* ignore safe area in swiftui redactions

### [3.19.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.19.1) (2026-08-27)


### Bug Fixes

* better handling of redaction overlay lifetime

## [3.19.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.19.0) (2026-08-19)


### Features

* indicate redacted nodes in the view hierarchy


### Bug Fixes

* better draw performance
* don't send segment titles for a redacted `UISegmentedControl`
* never redact Cobrowse's own overlay windows
* recognise every SwiftUI hosting controller, not just AnyView

### [3.18.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.18.1) (2026-08-12)

## [3.18.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.18.0) (2026-08-12)


### Features

* add `cobrowseUnredacted` to unredact individual UIKit views

## [3.17.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.17.0) (2026-08-11)


### Features

* device metrics

### [3.16.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.16.4) (2026-07-28)


### Bug Fixes

* session restoration fails
* Webview redaction scripts not loading

### [3.16.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.16.3) (2026-07-15)

### [3.16.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.16.2) (2026-07-14)

### [3.16.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.16.1) (2026-07-14)

## [3.16.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.16.0) (2026-07-14)


### Features

* Add laser pointer ripples


### Bug Fixes

* Embedded flutter views not rendering correctly
* ensure that the calculated latency is returned when a message tracking is concluded

### [3.15.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.15.1) (2026-06-03)


### Bug Fixes

* change minimum deployment target to iOS 15
* use content worlds when executing js

## [3.15.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.15.0) (2026-05-29)


### Features

* **cbor:** Cbor.SwiftEncodableEncoder
* highlight tool for swiftui and uikit
* Require Xcode 26.0.1
* switch CBOR encoder / decoder


### Bug Fixes

* performance optimisations of CBOR encoder
* resolve simulator OS version against iOS runtimes only
* skip `CBOR.encodeAny` for the view-tree hot path

## [3.14.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.14.0) (2026-04-16)


### Features

* Improved redaction for Flutter add-to-app


### Bug Fixes

* replace `@_implementationOnly` with `internal` imports

### [3.13.10](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.13.10) (2026-04-11)


### Bug Fixes

* make webview selectors non-null and init to an empty object

### [3.13.9](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.13.9) (2026-04-04)

### [3.13.8](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.13.8) (2026-04-04)


### Bug Fixes

* improve thread concurrency handling around ws acks
* improve view tree diffing
* update ordering of of message properties

### [3.13.7](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.13.7) (2026-01-27)


### Bug Fixes

* restore Cartfile to project

### 3.13.6 (2026-01-27)


### Bug Fixes

* fix redaction performance issue
* fix view attribute performance issues
* improve support for out-of-process rendered views (e.g. QLPreviewController)

### [3.13.5](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.13.5) (2026-01-07)


### Bug Fixes

* ensure content marked as unredacted is never redacted
* intermittent crash when calculating session metrics

### [3.13.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.13.4) (2025-11-12)


### Bug Fixes

* fix regression in legacy render method
* fix rendering of lottie animations

### [3.13.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.13.3) (2025-11-11)


### Bug Fixes

* ensure that session overlays aren't covered by other windows
* fix cases where input views would be redacted even when the first responder was not
* switch default render method to be more accurate and performant

### [3.13.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.13.2) (2025-11-10)


### Bug Fixes

* Improve performance of new render method
* session prompt dismissed when remote control consent disabled

### [3.13.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.13.1) (2025-11-04)


### Bug Fixes

* Bug where webview cleanup scripts were running when not needed

## [3.13.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.13.0) (2025-10-24)


### Features

* expose session timestamps
* redact inside shadow roots

## [3.12.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.12.0) (2025-10-15)


### Features

* expose ended_reason on Session


### Bug Fixes

* crash when redacting controllers that haven't loaded their views
* detect viewport misalignment in webviews

### [3.11.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.11.1) (2025-09-30)


### Bug Fixes

* fix cases where Webview redacted content could be exposed

## [3.11.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.11.0) (2025-09-18)


### Features

* Improved rendering method for iOS 26.0 ([docs](https://docs.cobrowse.io/sdk-features/advanced-features/ios/alternate-render-method))
* Support multi window drawing overlay
* Update the design of the default session indicators


### Bug Fixes

* Allow websocket method to be chosen via `CBIOWebSocketMethod`
* fix flicker with legacy redaction method
* fix webview clipping redactions inside content inset area
* Implement redaction fixes for special effect views

## [3.10.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.10.0) (2025-08-26)


### Features

* expose extra view attributes


### Bug Fixes

* Add session indicators to all windows
* ensure js is injected if needed when the selectors change
* rendering issues on iPad in the split-screen mode
* use lower scaling ratio but prefer hardware accelerated H.264 encoder on macOS

## [3.9.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.9.0) (2025-07-29)


### Features

* UIKit depth first view hierarchy


### Bug Fixes

* Avoid doesNotRecognizeSelector by always providing a method signature that will be ignored
* use `kCGWindowImageDefault` instead of `kCGWindowImageBoundsIgnoreFraming` as `CGWindowImageOption` when capturing app windows

### [3.8.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.8.1) (2025-07-12)


### Bug Fixes

* Handle unknown method signatures
* hide remote control consent when the agent cancels

## [3.8.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.8.0) (2025-07-04)


### Features

* session quality monitoring

## [3.7.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.7.0) (2025-05-20)


### Features

* add support for disappearing ink and multi agent drawings
* relay screen capturable state to agent frontend
* webview domain redaction config from sdk


### Bug Fixes

* fix a case where the SDK could fail to provide an initial frame after first connection
* Floor overscroll to ignore sub-point differences
* optimise textfield redaction logic

### [3.6.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.6.2) (2025-04-22)


### Bug Fixes

* Allow any Hashable to be passed as the ID

### [3.6.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.6.1) (2025-04-15)


### Bug Fixes

* ignore safe area insets when calculating view hierarchy bounds

## [3.6.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.6.0) (2025-04-15)


### Features

* require Xcode 16.0 or newer


### Bug Fixes

* safely handle webview redaction json errors
* use indexed tree structure for view tracking

### [3.5.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.5.1) (2025-04-08)


### Bug Fixes

* redaction in webview iframes

## [3.5.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.5.0) (2025-04-08)


### Features

* webview redaction rules

## [3.4.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.4.0) (2025-04-07)


### Features

* allow custom colors for laser pointer


### Bug Fixes

* ignore gestures for printer picker

### [3.3.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.3.1) (2025-03-25)

## [3.3.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.3.0) (2025-03-25)


### Features

* Add support for iOS 14 using URLSession
* add support for redaction playground
* support unredaction for Swift UI

## [3.2.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.2.0) (2025-02-19)


### Features

* Add setDeviceToken to `CobrowseIO` to register an APNS token with a device.
* add support to arrows and rectangles drawings

### [3.1.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.1.2) (2025-02-11)

### [3.1.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.1.1) (2025-02-11)

## [3.1.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.1.0) (2025-02-06)


### Features

* Add support for custom URLSession


### Bug Fixes

* use shared URLSession to allow request filtering via NSURLProtocol

## [3.0.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v3.0.0) (2025-01-27)


### ⚠ BREAKING CHANGES

* We have merged the Broadcast Extension framework into the main CobrowseSDK framework. You may need to update your project if you are using the Cobrowse full device mode for iOS.
* remove touch filtering delegate methods
* Removes the default 6 digit code UI and view controller from the SDK
* Removes the boolean versions of the fullDevice setter / getters. You should now use the more descriptive enum versions instead.
* The built Frameworks have been renamed to `CobrowseSDK` from `CobrowseIO` so that the main SDK class and the Framework names are different. This previously caused issues with Swift usage (which doesn't really allow for target naming that share exported symbol names). This will require updating your imports or build steps that use the CobrowseIO naming.
* Updated the minimum support Cobrowse API version to 1.21.0
* The built-in intercom integration support has been removed. To continue to support cobrowse Intercom integrations in your apps please set an Intercom user property called `CobrowseID` to the `CobrowseIO.instance.deviceId` value.
* `customData` is now restricted to string values only
* `CobrowseIORedacted` and `CobrowseIOUnredacted` now use `UIView` generic constraint for the array of views passed.
* No longer automatically register device push notification token. New `CobrowseIO.setDeiviceToken` that can be used to associate a device within the cobrowse dashboard with a push token.

- No need to annotate dictionary as `[String : Object]
- removed `k` prefix as it is an older Obj-C convention

**Before**
```swift
cobrowse.customData = [
    kCBIOUserEmailKey: "ios@example.com",
    kCBIODeviceNameKey: "iOS Demo"
] as [String : NSObject]
```

**After**
```swift
cobrowse.customData = [
    CBIOUserEmailKey: "ios@example.com",
    CBIODeviceNameKey: "iOS Demo"
]
```
* SwiftUI support: the `redacted()` view modifier for SwiftUI was renamed to `cobrowseRedacted()` to prevent namespace clashes with other libraries 

### Features

* invoke SDK callbacks on the main thread
* Make cobrowseShouldAllow methods private
* Merge extension framework into one CobrowseSDK framework
* only allow strings as customData
* Remove automatic intercom integration
* Remove bool versions of full device
* Remove default code and session UI
* Rename Frameworks to CobrowseSDK
* Rename redacted view modifier to cobrowseRedacted
* Update minimum API version to 1.21.0
* Use URLSession for iOS 13 & macOS 10.15 or above

### [2.33.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.33.2) (2024-11-13)


### Bug Fixes

* don't specify default port numbers (443 or 80) in the `Host` header

### [2.33.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.33.1) (2024-10-09)

## [2.33.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.33.0) (2024-10-04)


### Features

* add redactedViews and unredactedViews APIs for setting selectors
* use os_log based logging

### [2.32.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.32.3) (2024-09-25)


### Bug Fixes

* catch invalid selectors

### [2.32.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.32.2) (2024-09-20)


### Bug Fixes

* fix binary compatibility with newer Swift versions

### [2.32.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.32.1) (2024-09-14)


### Bug Fixes

* optimisations for dashboard selectors

## [2.32.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.32.0) (2024-09-11)


### Features

* SwiftUI dashboard redaction support


### Bug Fixes

* remote scrolling in WKWebView on iOS 17.4+
* remove kvo for webview progressing in favor of navigationDelegate for compliance with iOS 18

### [2.31.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.31.2) (2024-08-26)


### Bug Fixes

* prevent zombie webviews from dropping frames

### [2.31.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.31.1) (2024-07-29)


### Bug Fixes

* improve support for rendering Alert views

## [2.31.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.31.0) (2024-07-25)


### Features

* Improvements for webview redaction


### Bug Fixes

* ensure we only skip frames when the zoom has been user initiated

### [2.30.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.30.3) (2024-06-06)

### [2.30.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.30.2) (2024-06-05)


### Bug Fixes

* always use the alternate rendering method with Flutter

### [2.30.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.30.1) (2024-05-01)


### Bug Fixes

* Remove empty item in PrivacyInfo.xcprivacy

## [2.30.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.30.0) (2024-04-18)


### Features

* Add support for SwiftUI redaction

### [2.29.7](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.29.7) (2024-04-15)


### Bug Fixes

* Add privacy manifest to iOS, macOS and Extension frameworks
* fix unwanted green line in the screencasting stream

### [2.29.6](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.29.6) (2024-01-17)


### Bug Fixes

* make sure the SDK renders a new frame when the content of `UIImageView` changes

### [2.29.5](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.29.5) (2023-12-20)


### Bug Fixes

* ensure we don't query the dom when webview redaction isn't configured

### [2.29.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.29.4) (2023-12-19)


### Bug Fixes

* remove dependency on WKNavigationDelegate to prevent conflicts with error reporting sdks

### [2.29.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.29.3) (2023-12-08)


### Bug Fixes

* fix unredaction edge case when using multiple nested view controllers

### [2.29.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.29.2) (2023-11-10)

### [2.29.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.29.1) (2023-11-10)


### Bug Fixes

* remove the usage of @import within the sdk code

## [2.29.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.29.0) (2023-09-29)


### Features

* Allow capabilities to be set on a session object


### Bug Fixes

* Clear currentSession if error is retuned

### [2.28.6](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.28.6) (2023-09-11)


### Bug Fixes

* return the device capabilities when the server doesn't support capabilities

### [2.28.5](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.28.5) (2023-09-08)


### Bug Fixes

* ensure data from previous stream is discarded after switching

### [2.28.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.28.4) (2023-08-22)


### Bug Fixes

* ensure full redaction is removed when the keyboard animation is complete

### [2.28.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.28.3) (2023-08-18)


### Bug Fixes

* avoid webview dealloc crash
* improve redaction support inside WKWebViews

### [2.28.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.28.2) (2023-08-07)


### Bug Fixes

* apply workaround for iOS 15 remote touch issues.

### [2.28.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.28.1) (2023-07-31)


### Features

* allow setting capabilities on launch


### Bug Fixes

* improve socket liveness checking

## [2.28.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.28.0) (2023-07-19)


### Features

* Add redaction support to WKWebViews


### Bug Fixes

* rendering issue on iOS 17 beta

### [2.27.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.27.4) (2023-06-30)


### Bug Fixes

* **push:** Wait for shared application to be available to swizzle token and notification delegate methods
* trigger remote touches on WKWebViews via JavaScript code

### [2.27.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.27.3) (2023-06-05)


### Bug Fixes

* integration with the Intercom SDK v13

### [2.27.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.27.2) (2023-05-24)


### Bug Fixes

* remove exessive logging

### [2.27.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.27.1) (2023-05-22)


### Bug Fixes

* redaction does not apply on modal ViewControllers in the full-device mode
* redaction does not apply when ViewController's layout changes in the full-device mode

## [2.27.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.27.0) (2023-05-01)

### [2.26.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.26.4) (2023-04-27)

### [2.26.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.26.3) (2023-04-27)

### [2.26.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.26.2) (2023-04-27)


### Bug Fixes

* Allow broadcast upload extension to initialise with capabilities

### [2.26.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.26.1) (2023-04-13)


### Bug Fixes

* annotation and remote control capabilities are off in full-device mode on macOS

## [2.26.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.26.0) (2023-03-28)


### Features

* use Xcode 14.1

## [2.25.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.25.0) (2023-03-09)


### Features

* Support unredaction as a first class SDK feature


### Bug Fixes

* Fix macOS SDK crash: `-[__NSPlaceholderDictionary initWithObjects:forKeys:count:]: attempt to insert nil object from objects[4]``

### [2.24.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.24.1) (2023-03-06)


### Bug Fixes

* Fix creation of invalid context

## [2.24.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.24.0) (2023-03-02)


### Features

* allow new sessions to preempt existing ones
* Capabilities support
* **capabilities:** add dynamic capabilities functionality
* support non-FQDN socket URLs


### Bug Fixes

* encoding glitches on iPad with iOS 15 when in the split-screen mode
* redacted content is displayed after a full device session is ended

### [2.23.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.23.4) (2023-01-17)


### Bug Fixes

* Fix/UI text field redaction

### [2.23.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.23.3) (2023-01-16)


### Bug Fixes

* must push before linting as linting fetches from repo

### 2.23.2 (2023-01-16)


### Bug Fixes

* improve Carthage binary support

### [2.23.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.23.1) (2022-12-13)


### Features

* Remove all dependencies from the SDK. *Note*: if you are importing our Framework / XCFramework directly and not via a package manager, you can safely remove the previously required dependencies. If you are using a package manager this should be done automatically on upgrade to this version.


### Bug Fixes

* remove `kCGBitmapByteOrder32Little` CGBitmap option
* Try to fix excessive memory usage in the extension

### [2.22.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.22.4) (2022-11-08)

### [2.22.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.22.3) (2022-11-08)

### 2.22.2 (2022-11-08)

### [2.22.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.22.1) (2022-09-21)

## [2.22.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.22.0) (2022-09-20)


### Features

* Xcode 14 has dropped support for iOS versions below iOS 11, and macOS versions below 10.13, as well as the armv7 and i386 architectures. As such we have also dropped support for those platforms.
* Xcode 14 support


### Bug Fixes

* remote redaction not applying to UITextField in UIAlertController.

### [2.21.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.21.2) (2022-08-29)

### [2.21.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.21.1) (2022-08-29)

## 2.21.0 (2022-08-29)


### Features

* add ability to switch between window and full-device capturing mechanisms on macOS.
* add new cobrowseShouldAllowTouchEvent and cobrowseShouldAllowKeyEvent callbacks on macOS.
* implement a full-device confirmation prompt on macOS.
* implement localizable strings on macOS.

### [2.20.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.20.1) (2022-06-14)


### Bug Fixes

* make render method more aware of what's redacted to optimise render strategy

## [2.20.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.20.0) (2022-06-14)


### Features

* add API and License configuration to the sample app.

## [2.19.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.19.0) (2022-05-12)


### Features

* lock sessions to devices


### Bug Fixes

* deadlock in the ReplayKit frame source.
* EXC_BAD_ACCESS when working with CVImageBufferRef.
* full-device gets disabled when the ReplayKit suspends broadcasting.

## [2.18.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.18.0) (2022-04-19)


### Features

* expose new full device APIs
* set full_device state as enum properties


### Bug Fixes

* fix duplicate requests, update delegate api
* simplify broadcast extension check

### [2.17.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.17.1) (2022-02-07)


### Bug Fixes

* only call loaded event after call completes

## [2.17.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.17.0) (2022-02-02)


### Features

* add delegate method that's called the first time a session is fetched from the server

### [2.16.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.16.4) (2022-01-29)


### Bug Fixes

* use XCFramework for broadcast extension via Pods

### [2.16.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.16.3) (2022-01-28)


### Bug Fixes

* skip custom data updates that match the cached version

### [2.16.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.16.2) (2022-01-25)


### Bug Fixes

* fix full device mode when session are initiated with full_device already set to true

### [2.16.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.16.1) (2021-12-08)

## [2.16.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.16.0) (2021-11-15)


### Features

* send device and custom data on session creation

### [2.15.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.15.1) (2021-10-12)


### Bug Fixes

* restore macos build

## [2.15.0](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.15.0) (2021-09-08)


### Features

* add XCFramework of the broadcast extension

### [2.14.4](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.14.4) (2021-09-02)


### Bug Fixes

* the delegate can now be dynamically updates during an active session

### [2.14.3](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.14.3) (2021-08-10)


### Bug Fixes

* optimise lazy removal of redaction on next activation when possible

### [2.14.2](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.14.2) (2021-08-09)


### Bug Fixes

* ensure redacted views are cleaned up if no longer specified as redacted by the delegate

### [2.14.1](https://github.com/cobrowseio/cobrowse-sdk-ios-binary/releases/tag/v2.14.1) (2021-07-28)


### Bug Fixes

* replace redaction layers that are no longer valid

### [2.14.0] - 2021-07-13
- Added `Session.setFullDevice:callback:` API for setting desired full device state

### [2.13.1] - 2021-05-25
- Swift 5.4

### [2.13.0] - 2021-05-21
- Added support for overriding the default remote control consent prompt

### [2.12.0] - 2021-04-28
- Added API for setting full device state

### [2.11.0] - 2021-04-09
- Added API for getting full device state

### [2.9.0] - 2020-11-14
- Added support for arm64 to macOS and iOS simulator builds

### [2.8.0] - 2020-08-24
- Improves streaming quality and responsiveness
- Provides access to agent email when account settings allow
- Add support for requesting consent before using remote control tools

### [2.7.0] - 2020-07-15
- Add delegate method for handling screen capture permissions errors on MacOS
- Fixed an issue that could cause high CPU usage when redaction was active on iOS

### [2.6.5] - 2020-07-11
- Add support for realtime updates of session custom data

### [2.6.4] - 2020-07-10
- Fix for Open GL based layers with default iOS rendering method

### [2.6.3] - 2020-07-08
- Fixed memory leak on macOS

### [2.6.2] - 2020-07-07
- More suppport for Open GL based views on iOS
- Fixed tap gesture recognizer edge case

### [2.6.1] - 2020-06-25
- Multi-monitor support for MacOS

### [2.6.0] - 2020-06-21
- Enable swift module compatibilty
- Adds support for MacOS
- Add XCFramework build

### [2.5.0] - 2020-03-27
- Swift 5.2

### [2.4.0] - 2020-02-19
- Added support for pan gesture recognition

### [2.3.0] - 2020-01-21
- Switch to a faster rendering method

### [2.2.0] - 2020-01-15
- Added support for remote control of WKWebViews

### [2.1.0] - 2019-11-30
- Added support for full device capture

### [2.0.0] - 2019-11-05
- BREAKING: A confirmation prompt is now shown to the user by default when a session is requested.
            You can disable or change this using the Cobrowse delegate methods.
- BREAKING: You must now call [CobrowseIO.instance start] once you have set your license key and are
            for Cobrowse to start listening for session requests.
- BREAKING: The API for overriding session control has changed. It is now two methods `cobrowseShowSessionControls` and `cobrowseHideSessionControls`
- BREAKING: Added many nullability specifiers which will affect the Swift API
- BREAKING: Dropped SocketIO dependency in favour of using websockets directly
- BREAKING: Removed `onStatusTap` from API

### [1.15.0] - 2019-08-09
- Added plist setting for configuring render paths

### [1.14.7] - 2019-08-01
- Dependency version bump

### [1.14.6] - 2019-06-14
- Dynamically adjust render quality

### [1.14.5] - 2019-06-14
- Optimisations to keep devices responsive during continuous gesture

### [1.14.4] - 2019-06-11
- Fix reinitialisation of overlay on some devices caused by rotation event

### [1.14.2] - 2019-06-10
- Fixed potential crash parsing resource from server

### [1.14.0] - 2019-06-03
- Optimised rendering process to avoid excessive CPU usage when idle
