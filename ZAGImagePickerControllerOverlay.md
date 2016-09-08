## ZAGImagePickerButton
```objective-c
@interface ZAGImagePickerButton : UIButton
```

***

## ZAGImagePickerControllerOverlayDelegate
```objective-c
@protocol ZAGImagePickerControllerOverlayDelegate <NSObject>
```

### Optional methods
```objective-c
- (void)zagPickerOverlayCloseTapped;
- (void)zagPickerOverlayTakePhotoTapped;
- (void)zagPickerOverlayConfirmPhotoTapped;
```

***

## ZAGImagePickerControllerOverlay
```objective-c
@interface ZAGImagePickerControllerOverlay : UIView
```

### Public properties
```objective-c
@property (nonatomic, weak, nullable) id <ZAGImagePickerControllerOverlayDelegate> delegate;
```

### Public static methods
Return the camera overlay
```objective-c
+ (nonnull ZAGImagePickerControllerOverlay *)overlay;
```

### Public methods
Load confirmation interface
```objective-c
- (void)confirmTakenPhoto:(nonnull UIImage *)photo animated:(BOOL)animated;
```


