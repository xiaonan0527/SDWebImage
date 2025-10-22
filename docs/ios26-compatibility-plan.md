# iOS 26 Compatibility Upgrade Plan

## Background

This repository currently targets legacy toolchains (e.g. CocoaPods spec declares `s.platform = :ios, '5.0'`) and still relies on APIs that have been deprecated for several major iOS releases. In advance of iOS 26 we should assume that some of these deprecated entry points (notably `NSURLConnection`) could be removed entirely or exhibit undefined behavior when built with the new SDK. The goal of this plan is to capture the code areas that would block an upgrade and outline concrete mitigation steps.

## Key Findings from Code Scan

| Area | Findings | Source
| ---- | -------- | ------
| Networking stack | `SDWebImageDownloaderOperation` uses `NSURLConnection` and manual run loop management (`CFRunLoopRun`, `CFRunLoopStop`). `NSURLConnection` has been soft-deprecated since iOS 9; modern SDKs emit strict warnings and future removal is plausible. | [`SDWebImage/SDWebImageDownloaderOperation.m`](../SDWebImage/SDWebImageDownloaderOperation.m)
| Background execution | Background download support depends on `-[UIApplication beginBackgroundTaskWithExpirationHandler:]` without the `withName:` variant and uses manual thread management. Needs reevaluation against modern background execution policies in iOS 17+ and upcoming SDK behavior. | [`SDWebImage/SDWebImageDownloaderOperation.m` lines ~71-126](../SDWebImage/SDWebImageDownloaderOperation.m)
| Run loop usage | Custom worker threads call `CFRunLoopRun` with timeout hacks for iOS 5 (`NSFoundationVersionNumber_iOS_5_1`). These branches can be removed when raising the deployment target, simplifying threading for future iOS compatibility. | [`SDWebImage/SDWebImageDownloaderOperation.m` lines ~100-108](../SDWebImage/SDWebImageDownloaderOperation.m)
| GCD queue lifecycle | `SDWebImageCompat.h` defines `SDDispatchQueueRelease` to manually release queues when `OS_OBJECT_USE_OBJC` is `0`. Modern SDKs always enable Objective-C managed dispatch objects; the legacy branch adds code paths that will never execute on iOS 13+ and may trigger ARC diagnostics when compiling for future targets. | [`SDWebImage/SDWebImageCompat.h`](../SDWebImage/SDWebImageCompat.h)
| File system APIs | Disk cache relies on string-based `NSSearchPathForDirectoriesInDomains` and manual path concatenation. While still supported, the modern recommendation is `NSFileManager` URL-based APIs to get sandbox-relative directories safely under enhanced sandboxing expected in newer iOS versions. | [`SDWebImage/SDImageCache.m`](../SDWebImage/SDImageCache.m)
| Podspec / minimum deployment | CocoaPods spec still advertises iOS 5 support, which will conflict with building the library using an iOS 26 SDK that requires at least iOS 13 toolchains. | [`SDWebImage.podspec`](../SDWebImage.podspec)
| Test & example projects | Example targets should be updated to build with the latest Xcode templates (Scene delegate lifecycle, asset catalogs, etc.) to validate real-device behavior on iOS 26. | [`Examples/`](../Examples)

## Recommended Upgrade Steps

1. **Raise the Deployment Target and Modernize Tooling**
   - Update `SDWebImage.podspec`, Xcode project, and sample apps to require at least iOS 13 (or the minimum supported by the iOS 26 SDK once known).
   - Enable module support (`CLANG_ENABLE_MODULES = YES`), modern warnings, and use the latest Swift Package Manager manifest if distribution through SPM is desired.

2. **Replace `NSURLConnection` with `NSURLSession`**
   - Rebuild the downloader layer on top of `NSURLSession` using a shared `NSURLSessionConfiguration` with HTTP header overrides and pipelining / cache options equivalent to the current behavior.
   - Rework progressive download support using `URLSession:dataTask:didReceiveData:` callbacks.
   - Eliminate manual run loop spinning; rely on `NSURLSession` delegate queueing.

3. **Revisit Background Execution Strategy**
   - Use `beginBackgroundTaskWithName:expirationHandler:` and consider integrating `NSURLSessionConfiguration.backgroundSessionConfiguration` for resiliency.
   - Audit cancellation paths to ensure background tasks end correctly without depending on deprecated run loop tricks.

4. **Clean Up Legacy Compatibility Code**
   - Remove compile-time checks for platforms older than iOS 9 and simplify macros in `SDWebImageCompat.h`.
   - Replace manual dispatch queue release macros with ARC-obvious semantics.
   - Adopt nullability annotations and lightweight generics across headers to improve Swift interoperability.

5. **Update Disk Cache Implementation**
   - Transition to URL-based path APIs and adopt `NSFileProtectionCompleteUntilFirstUserAuthentication` where appropriate.
   - Review cache eviction to align with modern file system behavior (e.g., `NSURLResourceKey` changes on APFS).

6. **Validation & Testing**
   - Re-run the unit test suite (`Tests/`) under Xcode with the iOS 26 simulator once available.
   - Add targeted regression tests for progressive download, background task cancellation, and cache persistence.
   - Smoke-test example apps on physical hardware or TestFlight builds running the latest beta OS once available.

7. **Documentation & Distribution**
   - Update README, migration guides, and release notes to communicate the new minimum deployment target and API changes.
   - Coordinate with dependency managers (CocoaPods, Carthage, SwiftPM) to publish updated metadata.

## Open Questions & Risks

- **Exact minimum deployment target**: Pending Apple’s official announcement for the iOS 26 SDK. The plan assumes iOS 13 as a safe baseline but may need adjustment.
- **Behavioral differences in caching**: Moving to `NSURLSession` can change default caching semantics. We should verify parity with existing expectations, especially around custom headers and `SDWebImageDownloaderIgnoreCachedResponse`.
- **Third-party subspecs**: The WebP subspec depends on `libwebp`; ensure upstream binaries are available for the updated toolchain.

## Next Steps

1. Prototype an `NSURLSession`-backed downloader branch and run the existing test suite.
2. Incrementally remove legacy compatibility macros after raising the minimum target, verifying the public ABI remains stable.
3. Schedule beta testing on the earliest iOS 26 seeds to catch runtime regressions.
