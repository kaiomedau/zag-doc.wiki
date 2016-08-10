```objective-c
@interface ZAGUDate : ZAGUtility
```

Handle all date related actions

***

## Public methods
Returns the current locale
```
+ (nonnull NSLocale *)currentLocale;
```

Returns a dictionary containing day, month and year from given date
```objective-c
+ (nonnull NSDateComponents *)dateComponents:(nonnull NSDate *)date;
```

Returns month name for given month number
```objective-c
+ (nullable NSString *)monthName:(int)monthNumber;
```

Returns Short month name for given month number
```objective-c
+ (nullable NSString *)monthShortName:(int)monthNumber;
```

Returns formatted short date
```objective-c
+ (nonnull NSString *)shortDate:(nonnull NSDate *)date;
```

***

## Usage
1 Import the class
```objective-c
#import "ZAGUtility.h"
//OR
#import "ZAGUDate.h"
```

2 Evoke the static method
```objective-c
[ZAGUDate <method name>];
```