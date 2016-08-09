```objective-c
#import "ZAGViewController.h"
@interface ZAGViewController : UIViewController
```

This is the primary viewController class for the **ZAG iOS App**

It by default handles the `-registerForNotifications` and `-prefersStatusBarHidden` evocation as also the `+stopAllNotifications:` in the controller dealloc.
>See [ZAGUNotification](#) for more information on `+stopAllNotifications:`

***

## Public methods
- setGradientBackground:bottomColor:
- registerForNotifications

***
Blend the given colours into a gradient and apply it to the controller view.
```objective-c
- (void)setGradientBackground:(nonnull UIColor*)topColor bottomColor:(nonnull UIColor*)bottomColor
```

Handle notification registering. Called from controller `-viewDidLoad` method.
```objective-c
- (void)registerForNotifications;
```