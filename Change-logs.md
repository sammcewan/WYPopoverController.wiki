**Version 0.1.6** @ 11.10.2013

- Replaced `-popoverControllerShouldDismiss:` by `-popoverControllerShouldDismissPopover:` on delegate
- Replaced `-popoverControllerDidDismiss:` by `-popoverControllerDidDismissPopover:` on delegate
- Added `-popoverController:willRepositionPopoverToRect:inView:` on delegate
- Automatic use of `edgesForExtendedLayout = UIExtendedEdgeNone` on view controllers embed in an `UINavigationController` with iOS7
- Added *none* arrow direction ~> popover is always centered on screen ( credits to [scastria](https://github.com/scastria) )
- Added convenient `-presentPopoverAsDialogAnimated:` method in order to present popover without any arrow direction and anchored view needed ( credits to [scastria](https://github.com/scastria) )
- Fixed unspecified popover content size when it is used with `UINavigationController` on iOS7

**Version 0.1.5** @ 2.10.13

- Added ability to change overlay background color ( credits to [shkutkov](https://github.com/shkutkov) ).
- Fixed few compile warnings.
- Fixed potential keyboard observer crash when popover is released ( credits to [cbess](https://github.com/cbess) ).

**Version 0.1.4** @ 18.9.13

- Added `popoverContentSize` getter and setter ( credits to [stephanheilner](https://github.com/stephanheilner) ).
- Fixed build support with iOS 6 SDK ( credits to [bizz84](https://github.com/bizz84) ).
- Fixed drawing glitches with iOS 7.

**Version 0.1.3** @ 15.9.13

- Added iOS7 support with default theme colors.
- Added `innerStrokeColor` and `outerStrokeColor` ( credits to [shkutkov](https://github.com/shkutkov) ).
- Fixed size of the view controller’s view while displayed in a popover.
- Property `strokeColor` was deprecated.

**Version 0.1.2** @ 8.9.13

- Added support keyboard show / hide.
- Added `minOuterCornerRadius` appearance property.
- Fixed performance.
- Fixed generation of colors from `tintColor`.
- Replaced device orientation change notification by interface orientation change notification.

**Version 0.1.1** @ 31.8.13

- Added support for *UIStoryBoard*.
- Replaced `[UIWindow sendEvent]` sizzled method by `[UIView hitTest]` ( credits to [thantthet](https://github.com/thantthet "thantthet's profile") ).

**Version 0.1.0** @ 16.8.13

- Initial release.