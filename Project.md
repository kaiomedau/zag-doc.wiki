```objective-c
@interface Project : NSManagedObject
```

Handle project related data

***

## CoreData Properties
```objective-c
@property (nullable, nonatomic, retain) NSNumber *id;
@property (nullable, nonatomic, retain) NSString *name;
@property (nullable, nonatomic, retain) Icon *icon;
@property (nullable, nonatomic, retain) NSSet<Refund *> *refund;
```

## CoreData Generated Accessors
```objective-c
- (void)addRefundObject:(Refund *)value;
- (void)removeRefundObject:(Refund *)value;
- (void)addRefund:(NSSet<Refund *> *)values;
- (void)removeRefund:(NSSet<Refund *> *)values;
```

***

## Public methods
Creates project with given data
```objective-c
+ (nullable Project *)project:(nullable NSDictionary*)data;
```

Add or update all given projects
```objective-c
+ (void)populateProjectEntity:(nonnull NSArray *)categories;
```


Returns entity name
```objective-c
+ (nonnull NSString *)entity;
```

Returns the first project in alphabetic order
```objective-c
+ (nullable Project *)fistProject;
```

Returns the last used project or first project in alphabetic order
```objective-c
+ (nonnull Project *)project;
```