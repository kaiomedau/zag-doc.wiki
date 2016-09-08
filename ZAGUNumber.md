```objective-c
@interface ZAGUNumber : ZAGUtility
```

## Public methods
Returns a formatted string for given decimal number
```objective-c
+ (nonnull NSString *)amountToString:(nonnull NSDecimalNumber *)number includeCurrencySymbol:(BOOL)symbol;
```

Returns a formattd string for given decimal number
```objective-c
+ (nonnull NSString *)distanceToString:(nonnull NSDecimalNumber *)amount includeDeceimals:(BOOL)decimals;
```

```objective-c
Remove all characters BUT numbers
+ (nullable NSString *)keepOnlyNumbers:(nonnull NSString *)string;
```

Returns the money value for a given distance
```objective-c
+ (nonnull NSDecimalNumber *)valueForDistance:(nonnull NSDecimalNumber *)distance;
```

Returns result btween resultMax and resultMin according to the variation max and min
```objective-c
+ (float)valueBetweenMax:(float)max min:(float)min withResultMax:(float)resultMax resultMin:(float)resultMin andVariation:(float)variation;
```

Returns the correct symbol for given refund amount type
```objective-c
+ (nonnull NSString *)localeSymbolForRefundType:(nonnull NSString *)type;
```

***

## Usage
1 Import the class
```objective-c
#import "ZAGUtilities.h"
//OR
#import "ZAGUNumber.h"
```

2 Evoke the needed method
```objective-c
[ZAGUNumber <method name>];
```