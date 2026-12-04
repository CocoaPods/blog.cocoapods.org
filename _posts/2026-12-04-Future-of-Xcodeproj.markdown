---
layout: post
title: "The future of Xcodeproj"
author: amorde
categories: cocoapods
---

## Trunk is now read-only

[Two years ago](https://blog.cocoapods.org/CocoaPods-Specs-Repo/) we announced our plan to move the CocoaPods specs repo (Trunk) to be read-only, and this week Trunk switched to read-only mode. We've allowed a few emergency Pod updates this week, but intend to stop that soon. Your builds won't break, but you should be looking at using Swift PM by this point.

Given that CocoaPods has been operating at a snail's pace for the last few years, we think it's time to consider other key parts of infrastructure which have been maintained by the team. The key one being Xcodeproj.

Xcodeproj is a Ruby gem which allows someone to read/write to the `.xcodeproj` and `.xcworkspace` files used in Xcode projects. It handles a bunch of weird edge cases, has a great API and is used across the Ruby ecosystem.

Given that Xcode support is a constant moving target, we realize that being the ones in charge of this dependency is probably not a great idea long-term. So, we reached out to the fastlane team, who are actively using Xcodeproj for things like building, code signing and versioning, and offered them maintainership.

They agreed that it makes sense and will be taking over maintenance soon.

## Xcodeproj transitioning to fastlane

Concretely, the [Xcodeproj](https://github.com/CocoaPods/Xcodeproj) repo will move to the [fastlane GitHub org](https://github.com/fastlane), and we will be adding the fastlane team as maintainers of the Ruby gem. [Nanaimo](https://github.com/CocoaPods/nanaimo), the library that handles reading and writing the textual format used by `.xcodeproj` files, will move as well. Huge thanks to the fastlane folks for volunteering to serve as steward of these libraries going forward!

_Edit December 4 2026: Added note about Nanaimo moving as well._

## Future Ruby version breakages

As part of Xcodeproj transitioning to fastlane, Xcodeproj's next major release (`2.0`) will [no longer support](https://github.com/CocoaPods/Xcodeproj/pull/1053) Ruby 2.6. _This means that it will no longer work with the Ruby that comes with macOS by default._

Ruby 2.6 has been EOL since April 2022, when it received its final update of `2.6.10`. Apple has also [warned](https://developer.apple.com/documentation/macos-release-notes/macos-catalina-10_15-release-notes#Scripting-Language-Runtimes) that Ruby will at some point be removed from macOS entirely in a future version. We recommend projects that still use CocoaPods or other Ruby-based tooling such as fastlane to use more modern Ruby versions. You can use Homebrew or Ruby-specific tools such as [rvm](https://rvm.io/) or [rbenv](https://github.com/rbenv/rbenv) to manage Ruby installations on your machine.

For CocoaPods, this means that CocoaPods will likely need to drop `2.6` support soon as well in order to be compatible with newer Xcodeproj and Ruby versions. Maintaining `2.6` support has been quite difficult as other dependencies in the ecosystem have dropped support for it. When CocoaPods does drop support for `2.6`, it will come in a `2.0` update.

A CocoaPods 2.0 release (if/when it arrives) may also take the opportunity to drop support for other uncommonly used features in order to support continued maintenance going forward.

## Contact

If you have questions, you can contact the team via <info@cocoapods.org>.
