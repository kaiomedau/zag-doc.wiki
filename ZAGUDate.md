```objective-c
@interface ZAGUDate : ZAGUtility
```

Handle all date related actions

***

## Public methods
* + dateComponents:
* + monthName:
* + monthShortName:
* + shortDate:


Return a dictionary containing day, month and year from given date
```objective-c
+ (nonnull NSDateComponents *)dateComponents:(nonnull NSDate *)date;
```

Return month name for given month number
```objective-c
+ (nullable NSString *)monthName:(int)monthNumber;
```

Return Short month name for given month number
```objective-c
+ (nullable NSString *)monthShortName:(int)monthNumber;
```

Return formatted short date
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