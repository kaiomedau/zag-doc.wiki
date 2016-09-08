```objective-c
@interface ZAGRefundTypeSelector : UIView
```

## Public static methods
Return the last used refund type
```objective-c
+ (nonnull NSString *)lastUsedRefundType;
```

## Public methods
Show selector - Alpha and Hidden
```objective-c
- (void)showTypeSelectorAnimated:(BOOL)animated;
```

Hide selector - Alpha and Hidden
```objective-c
- (void)hideTypeSelectorAnimated:(BOOL)animated;
```

Refresh selector for given refund
```objective-c
- (void)refreshWithRefund:(nonnull Refund *)refund;
```

Return current selected refund type
```objective-c
- (nonnull NSString*)getRefundType;
```


