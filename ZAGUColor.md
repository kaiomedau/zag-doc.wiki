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
+ (nonnull UIColor *)greenColor;        //GREEN
+ (nonnull UIColor *)redColor;          //RED
+ (nonnull UIColor *)yellowColor;       //YELLOW
+ (nonnull UIColor *)purpleColor;       //PURPLE
+ (nonnull UIColor *)purpleLightColor;  //PURPLE LIGHT
+ (nonnull UIColor *)purpleDarkColor;   //PURPLE LIGHT
+ (nonnull UIColor *)grayPurpleLightColor; //GRAY PURPLE LIGHT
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