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

Returns path for file name
```objective-c
+ (nullable NSString *)documentsPathForFileName:(nonnull NSString *)name;
```

Wait given seconds before execute block
```objective-c
+ (void)wait:(float)seconds andCall:(void(^ _Nullable)(void))block;
```

Save object at user defaults
```objective-c
+ (void)saveObject:(nonnull id)object forKey:(nonnull NSString *)key;
```

Remove object for given key
```objective-c
+ (void)removeObjectForKey:(nonnull NSString *)key;
```

Get object from user default
```objective-c
+ (nullable id)getObjectForKey:(nonnull NSString *)key;
```

## Public Static methods
Local email validations
```objective-c
+ (BOOL)validateEmail:(nonnull NSString *)email;
```

Local password validations
```objective-c
+ (BOOL)validatePassword:(nonnull NSString *)password;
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