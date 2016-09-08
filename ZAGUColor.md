```objective-c
@interface ZAGUColor : ZAGUtility
```

Handle all color related actions

***

## Public methods
Return color with given RGB array and alpha
```objective-c
+ (nonnull UIColor *)colorFromArray:(nonnull NSArray*)array alpha:(float)alpha;
```

Return color from the ZAG pallet
```objective-c
+ (nonnull UIColor *)whiteColor;        
+ (nonnull UIColor *)whiteColorWithAlpha:(float)alpha;
+ (nonnull UIColor *)greenColor;
+ (nonnull UIColor *)greenColorWithAlpha:(float)alpha;
+ (nonnull UIColor *)redColor;
+ (nonnull UIColor *)redColorWithAlpha:(float)alpha;
+ (nonnull UIColor *)yellowColor;
+ (nonnull UIColor *)purpleColor;
+ (nonnull UIColor *)purpleLightColor;
+ (nonnull UIColor *)purpleDarkColor;
+ (nonnull UIColor *)grayPurpleLightColor;
+ (nonnull UIColor *)grayColor;
```

Returns a completely random color
```objective-c
+ (nonnull UIColor *)randomColor;
```


Return a specific color for the given refund status
```objective-c
//Takes RefundStatus
+ (nonnull UIColor *)colorForRefundStatus:(int)status;
```

Return a specific color for the given refund **group** status
```objective-c
//Takes: RefundStatus or RefundGroupStatus
//takes RefundGroupStatus
+ (nonnull UIColor *)colorForRefundGroupStatus:(int)status;
```

***

## Usage
1. Import the class
```objective-c
#import "ZAGUtility.h"
//OR
#import "ZAGUColor.h"
```

2. Evoke the static method
```objective-c
[ZAGUColor <method name>];
```