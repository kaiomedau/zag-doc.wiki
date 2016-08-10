```objective-c
@interface ZAGUImage : ZAGUtility
```

## Public methods
//Saves the given image to documents folder and return it's path
```objective-c
+ (nonnull NSString *)saveImageToDocumentsFolder:(nonnull UIImage *)image;
```

Load and returns image from given path
```objective-c
+ (nullable UIImage *)imageNamed:(nonnull NSString *)name;
```

***

## Usage
1 Import the class
```objective-c
#import "ZAGUtilities.h"
//OR
#import "ZAGUImage.h"
```

2 Evoke the needed method
```objective-c
[ZAGUImage <method name>];
```
