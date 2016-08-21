```objective-c
@interface ZAGUHelper : ZAGUtility
```

Handles general actions to help the other ZAGUtilities

## Public methods
Returns a UUID string
```objective-c
+ (nonnull NSString *)uuid;
```

Returns the App documents path
```objective-c
+ (nonnull NSString *)documentsPath;
```

***


## Usage
1 Import the class
```objective-c
#import "ZAGUtility.h"
//OR
#import "ZAGUHelper.h"
```

2 Evoke the static method
```objective-c
[ZAGUHelper <method name>];
```
