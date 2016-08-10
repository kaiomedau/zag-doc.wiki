```objective-c
@interface ZAGUNumber : ZAGUtility
```

## Public methods
//Returns an formatted string for given decimal number
```objective-c
+ (nonnull NSString *)amountToString:(nonnull NSDecimalNumber *)number includeCurrencySymbol:(BOOL)symbol;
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