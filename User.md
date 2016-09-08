```objective-c
@interface User : NSManagedObject
```

Handle user related data

## CoreData Properties
```objective-c
@property (nullable, nonatomic, retain) NSNumber *admin;
@property (nullable, nonatomic, retain) NSString *email;
@property (nullable, nonatomic, retain) NSNumber *id;
@property (nullable, nonatomic, retain) NSString *name;
@property (nullable, nonatomic, retain) NSString *token;
```

***

## Public methods
```objective-c
+ (nullable User *)getUser;
```
