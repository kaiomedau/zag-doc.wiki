```objective-c
@interface Icon : ZAGNSManagedObject
```

## CoreData Properties
```objective-c
@property (nullable, nonatomic, retain) NSString *name;
@property (nullable, nonatomic, retain) NSString *uuid;
@property (nullable, nonatomic, retain) Category *category;
@property (nullable, nonatomic, retain) Project *project;
```

***

## Public methods
Create or update icon with given data
```objective-c
+ (nonnull Icon *)iconWithData:(nonnull NSDictionary *)data;
```