```objective-c
@interface ZAGViewController : UIViewController
```

This is the primary viewController class for the **ZAG iOS App**

It by default handles the `-registerForNotifications` and `-prefersStatusBarHidden` evocation as also the `ZAGUNotification +stopAllNotifications:` in the controller dealloc.


***

## Public methods
Blend the given colours into a gradient and apply it to the controller view.
```objective-c
- (void)setGradientBackground:(nonnull UIColor*)topColor bottomColor:(nonnull UIColor*)bottomColor
```

Handle notification registering. Called from controller `-viewDidLoad` method.
```objective-c
- (void)registerForNotifications;
```

Remove the keyboard
```objective-c
- (void)dismissKeyboard;
```

***

## Usage
#### registerForNotifications
To register custom notifications just declare the `registerForNotifications` method in the controller class
```objective-c
- (void)registerForNotifications{
    [super registerForNotifications]; //Evoke superClass

    //Add keyboard notifications
    [ZAGUNotification notification:UIKeyboardWillShowNotification observer:self selector:@selector(keyboardWillShow:)];
    [ZAGUNotification notification:UIKeyboardWillHideNotification observer:self selector:@selector(keyboardWillHide:)];
}
```
>Check [ZAGUNotification](ZAGUNotification) page for more info on ZAG notifications

***

## ZAGFetchViewController
```objective-c
@interface ZAGFetchViewController : ZAGViewController
```

Handles partial NSFetchRequest implementation

### Public properties
```objective-c
//Fetch Results Controller
@property (nonatomic, strong, nullable) NSFetchedResultsController * fetchedResultsController;
//TableView
@property (nonatomic, weak, nullable) UITableView * tableView;
@property (nonatomic, readwrite) BOOL groupSectionRows;
```

***

### Public methods
Evoked once a Refund is created
```objective-c
- (void)newRefundAdded; 
```

```objective-c
- (void)refundRemoved;
```