---
layout: post
title: "CocoaPods Trunk is now read-only"
author: amorde
categories: cocoapods
---

[Two years ago](https://blog.cocoapods.org/CocoaPods-Specs-Repo/) we announced our plan to move the CocoaPods specs repo (Trunk) to be read-only.

During the first week of November 2026, a brown-out was performed, temporarily making Trunk read-only as a warning for folks still publishing Pods.

Earlier this week on December 2nd, Trunk officially switched to read-only mode. No Pod updates are being accepted at this point.

## Xcodeproj transitioning to Fastlane

[Xcodeproj](https://github.com/CocoaPods/Xcodeproj), the Ruby gem that handles `.xcodeproj` reading and writing, will be transitioning to the [Fastlane team](https://github.com/fastlane). The repo will be transferred from the CocoaPods org to the [Fastlane](https://github.com/fastlane) org. Huge thanks to the Fastlane folks for volunteering to serve as steward of this library going forward!

## Future Ruby version breakages

As part of Xcodeproj transitioning to Fastlane, Xcodeproj's next major release (`2.0`) will [no longer support](https://github.com/CocoaPods/Xcodeproj/pull/1053) Ruby 2.6. This means that it will no longer work with the Ruby that comes with macOS by default.

Ruby 2.6 has been EOL since April 2022, when it received its final update of `2.6.10`. Apple has also warned that Ruby will at some point be removed from macOS entirely in a future version. We recommend projects that still use CocoaPods or other Ruby-based tooling such as Fastlane to use more modern Ruby versions. You can use Homebrew or Ruby-specific tools such as [rvm](https://rvm.io/) or [rbenv](https://github.com/rbenv/rbenv) to manage Ruby installations on your machine.

For CocoaPods, this means that CocoaPods will likely need to drop `2.6` support soon as well in order to be compatible with newer Xcodeproj and Ruby versions. Maintaining `2.6` support has been quite difficult as other dependencies in the ecosystem have dropped support for it. When CocoaPods does drop support for `2.6`, it will come in a `2.0` update.

A CocoaPods 2.0 release (if/when it arrives) may also take the opportunity to drop support for other uncommonly used features in order to support continued maintenence going forward.

## Contact

If you have questions, you can contact the team via <info@cocoapods.org>, or Orta at <cocoapods@orta.io> /  Bluesky: [@orta.io](https://bsky.app/profile/orta.io/).
