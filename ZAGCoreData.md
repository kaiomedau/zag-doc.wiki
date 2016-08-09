```objective-c
#import <Foundation/Foundation.h>
@interface ZAGCoreData : NSObject
```

***

## Public methods
- **+sharedInstance**
- **-initManagedDocument:**
- **-mainContext**
- **-save**
- **-rowCount:**

***

Singleton initialiser 
```objective-c
+ (nonnull id)sharedInstance;
```

Load or create the core data file and initialise the main managed object
```objective-c
- (void)initManagedDocument:(void(^ _Nullable)(void)) completion;
```

Return the main context
```objective-c
- (nullable NSManagedObjectContext*) mainContext;
```

Save main context
```objective-c
- (void)save;
```

Return row count for a given entity
```objective-c
- (int)rowCount:(nonnull NSString *)entity;
```


## Usage
1. Import the class
```objective-c
#import "ZAGCData.h"
//OR
#import "ZAGCoreData.h"
```

2. Init ZAGCoreData singleton and main ManagedDocument
```objective-c
//This will create or load the coredata file and initialize the manage document
[[ZAGCoreData sharedInstance] initManagedDocument:^{
    NSLog(@"ManagedDocument loaded");
}];
```

>Make sure to create/load the Managed document before making any CoreData requests or the application will crash.