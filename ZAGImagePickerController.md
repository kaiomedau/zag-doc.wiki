## ZAGImagePickerControllerDelegate
```objective-c
@protocol ZAGImagePickerControllerDelegate <NSObject>
```

### Optional methods
```objective-c
- (void)zagPickerControllerDidCancel;
- (void)zagPickerControllerDidFinishWithImage:(nonnull UIImage *)image;
```

***

## ZAGImagePickerController
```objective-c
@interface ZAGImagePickerController : UIImagePickerController
```

## Public methods
```objective-c
- (void)presentWithDelegate:(nonnull UIViewController <ZAGImagePickerControllerDelegate> *)pickerDelegate;
```
```objective-c
- (void)presentWithDelegate:(nonnull UIViewController<ZAGImagePickerControllerDelegate> *)pickerDelegate andImage:(nullable UIImage *)image;
```
