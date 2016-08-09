```objective-c
@interface ZAGUColor : ZAGUtility
```

Handle all color related actions

***

## Private constants
* **ZAGColorRed** - Color Red from ZAG pallet
* **ZAGColorGreen** - Color Green from ZAG pallet
* **ZAGColorYellow** - Color Yellow from ZAG pallet
* **ZAGColorPurple** - Color Purple from ZAG pallet
* **ZAGColorPurpleLight** - Color Purple Light from ZAG pallet

***

## Public methods
* Colors
  * + greenColor
  * + redColor 
  * + yellowColor
  * + purpleColor
  * + purpleLightColor
* + colorForRefundStatus
* + colorForRefundGroupStatus


Return color from the ZAG pallet
```objective-c
+ (nonnull UIColor *)greenColor;        //GREEN
+ (nonnull UIColor *)redColor;          //RED
+ (nonnull UIColor *)yellowColor;       //YELLOW
+ (nonnull UIColor *)purpleColor;       //PURPLE
+ (nonnull UIColor *)purpleLightColor;  //PURPLE LIGHT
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