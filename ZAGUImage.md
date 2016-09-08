```objective-c
@interface ZAGUImage : ZAGUtility
```

## Public contants
* **ZAGImageTypePNG**
* **ZAGImageTypeJPEG**

***

## Public methods
Saves given image to documents folder and return it's path
```objective-c
+ (nonnull NSString *)saveImageToDocumentsFolder:(nonnull UIImage *)image type:(nonnull NSString *)type;
```

Delete image with given name and type
```objective-c
+ (void)deleteImageNamed:(nonnull NSString *)name ofType:(nonnull NSString *)type;
```

Load and returns image from given path
```objective-c
+ (nullable UIImage *)imageNamed:(nonnull NSString *)name ofType:(nonnull NSString *)type;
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