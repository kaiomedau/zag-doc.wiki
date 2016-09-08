```objective-c
@interface ZAGCardAmount : ZAGCard
```
> **Note**: This class is linked to `ZAGCardAmount.xib` file

*** 

## Public methods
Return the card amount - typed or set
```objective-c
- (nonnull NSDecimalNumber *)getContentAmount;
```

Update the amount content type. Changes currency symbol and amount formatting
```objective-c
- (void)updateCardContentType:(nonnull NSString *)type;
```

Enter or leave editing mode
```objective-c
- (void)enterLabelMode:(BOOL)enter animated:(BOOL)animated;
- (void)startEditingAmount;
- (void)stopEditingAmount;
- (BOOL)isInLabelMode;
```