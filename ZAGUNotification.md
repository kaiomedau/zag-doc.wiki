```objective-c
@interface ZAGUNotification : ZAGUtility
```

***

## Public constants
* **ZAGNotificationRefundAdded** - Triggered when new refund is added
* **ZAGNotificationRefundRemoved** - Triggered when refund is removed
* **ZAGNotificationRefundUpdated** - Triggered when refund is updated
* **ZAGNotificationRefundSelected** - Triggered when a detail refund is selected
* **ZAGNotificationRefundTypeChanged** - Triggered when the refund type button is pressed
* **ZAGNotificationSlideToPage** - Triggered when the main container needs to change its page
* **ZAGNotificationDidSlideToPage** - Triggered when the main container finish changing page
* **ZAGNotificationHistoryPresentLastDetails** - Triggered when refund editing ends

***

## Public methods
Register notification for a given observer
```objective-c
+ (void)notification:(NSString *)notification observer:(id)observer selector:(SEL)selector;
```

Post a given notification to notification center
```objective-c
+ (void)notify:(NSString *)notification;
```

Post notification and pass an object
```objective-c
+ (void)notify:(NSString *)notification withObject:(nullable id)object
```

Remove single notification from observer
```objective-c
+ (void)stopNotification:(NSString *)notification observer:(id)observer;
```

Remove all notifications from observer
```objective-c
+ (void)stopAllNotifications:(id)observer;
```

***

## Usage
1. Import the ZAG notification class
```objective-c
#import "ZAGUtility.h"
//OR
#import "ZAGUNotification.h"
```

2. Evoke the needed method
```objective-c
[ZAGUNotification <method name>];
```