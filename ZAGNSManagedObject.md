```objective-c
@interface ZAGNSManagedObject : NSManagedObject
```

## Public methods
Return entity name
```objective-c
+ (nonnull NSString *)entity;
```

Return objects count
```objective-c
+ (int)count;
```

Returns the first object from model
```objective-c
+ (nullable ZAGNSManagedObject *)firstObject;
```

Returns the last object from model
```objective-c
+ (nullable ZAGNSManagedObject *)lastObject;
```

Return default Fetch request for Refund class
```objective-c
+ (nonnull NSFetchRequest *)defaultRefundFetchRequest:(BOOL)ascending;
```