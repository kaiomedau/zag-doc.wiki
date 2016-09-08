## ZAGSelectorType
### Public types
* **ZAGSelectorTypeProject** - Used for menus with contents related to the **Project** entity
* **ZAGSelectorTypeCategory** - Used for menus with contents related to the **Category** entity

***

## ZAGSelectorDelegate
```objective-c
@protocol ZAGSelectorDelegate <NSObject>
```

### Optional methods
Passes the object `NSManagedObject` corresponding to the row selected. 
```objective-c
- (void)ZAGSelectorOptionSelected:(nonnull id)option;
```

***

## ZAGSelectorViewController
```objective-c
@interface ZAGSelectorViewController : ZAGViewController
```

### Public properties
```objective-c
@property (nonatomic, assign, nullable) id <ZAGSelectorDelegate> delegate;
```

### Public methods
Returns ZAGSelectorViewController from the main storyboard
```objective-c
+ (nonnull ZAGSelectorViewController*)selector;
```

Returns a selector view controller with a fetch request type
```objective-c
+ (nonnull ZAGSelectorViewController*)selectorOfType:(ZAGSelectorType)type;
```

Set the type for a previous created selector view controller
```objective-c
- (void)setSelectorType:(ZAGSelectorType)selectorType;
```

Set start position
```objective-c
- (void)setInitialPositionY:(CGFloat)position;
```

Set cells height
```objective-c
- (void)setMenuCellHeight:(CGFloat)menuCellHeight;
```

***

## Usage
1 Import the controller class
```objective-c
#import "ZAGSelectorViewController.h"
```

2 Alloc and present the new selector controller
```objective-c
//Load the selector
ZAGSelectorViewController *selector = [ZAGSelectorViewController selectorOfType:<type>];
[selector setDelegate:<self>]; //Set the delegate for it
    
//Grants transparency to modal controller - optional
[selector setModalPresentationStyle:UIModalPresentationOverCurrentContext];
//Finally, present the selector controller
[self presentViewController:selector animated:<BOOL> completion:<Block>];
```