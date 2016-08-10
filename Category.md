```objective-c
@interface Category : NSManagedObject
```

## CoreData Properties
```objective-c
@property (nullable, nonatomic, retain) NSNumber *id;
@property (nullable, nonatomic, retain) NSString *name;
@property (nullable, nonatomic, retain) Icon *icon;
@property (nullable, nonatomic, retain) NSSet<Refund *> *refund;
```

## Public methods
Create category with given data
```objective-c
+ (nullable Category *)category:(nullable NSDictionary*)data;
```

Add or update all given categories
```objective-c
+ (void)populateCategoryEntity:(nonnull NSArray *)categories;
```

Returns entity name
```objective-c
+ (nonnull NSString *)entity;
```

Returns the first category from list
```objective-c
+ (nullable Category *)firstCategory;
```

Returns the last used category or first category in alphabetic order
```objective-c
+ (nonnull Category *)category;
```