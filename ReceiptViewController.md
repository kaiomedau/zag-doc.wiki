## ReceiptViewControllerDelegate
```objective-c
@protocol ReceiptViewControllerDelegate <NSObject>
```

### Optional methods
```objective-c
- (void)receiptControllerThrowReceiptInTrash;
- (void)receiptControllerRetakeReceiptPhoto;
```

***

## ReceiptViewController

```objective-c
@interface ReceiptViewController : ZAGViewController
```

## Public static methods
Return ReceiptViewController from main storyboard
```objective-c
+ (nonnull ReceiptViewController*)receiptController;
```

## Public methods
Set image to view and delegate
```objective-c
- (void)setImage:(nonnull UIImage*)image andDelegate:(nonnull UIViewController<ReceiptViewControllerDelegate>*)delegate;
```
