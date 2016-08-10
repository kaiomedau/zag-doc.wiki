```objective-c
@interface Project : NSManagedObject
```

Handles projects related data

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