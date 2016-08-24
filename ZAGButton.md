```objective-c
IB_DESIGNABLE
@interface ZAGButton : UIButton
```

Displays a ZAG styled button

## Public types
### ZAGButtonState
   * ZAGBStateWaiting
   * ZAGBStateNext
   * ZAGBStateFinish

## Public methods
Handles all the needed updates for given state
```objective-c
- (void)updateZAGButtonState:(ZAGButtonState)state;
```