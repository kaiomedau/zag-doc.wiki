## ZAGCardDelegate
```objective-c
@protocol ZAGCardDelegate <NSObject>
```

### Optional methods
Triggered every time a card is touched
```objective-c
- (void)ZAGCardTapped:(nonnull ZAGCard *)card;
```

```objective-c
- (void)ZAGCardAmountTapped:(nonnull ZAGCard *)card;
- (void)ZAGCardProjectTapped:(nonnull ZAGCard *)card;
- (void)ZAGCardCategoryTapped:(nonnull ZAGCard *)card;
- (void)ZAGCardReceitTapped:(nonnull ZAGCard *)card;
- (void)ZAGCardDescriptionTapped:(nonnull ZAGCard *)card;
```


***


## ZAGCard

```objective-c
@interface ZAGCard : UIView
```

### Public properties
```objective-c
@property (nonatomic, assign, nullable) id <ZAGCardDelegate> delegate;
@property (nonatomic, strong, nullable) id content;
@property (nonatomic, weak, nullable) UIView *tintView;
@property (nonatomic, readwrite) CGFloat defaultHeight;
@property (nonatomic, readwrite) CGPoint defaultPosition;
@property (nonatomic, weak, nullable) ZAGCardTitle *cardTitle;
```

***

### Public static methods
Load and return card from nib
```objective-c
+ (nonnull ZAGCard *)card;
```

Load, set delegate and return card
```objective-c
+ (nonnull ZAGCard *)cardWithDelegate:(nonnull id<ZAGCardDelegate>)delegate;
```

Create an specific ZAGCard subclass card
```objective-c
+ (nullable ZAGCard *)cardOfClass:(_Nonnull Class)class withDelegate:(nonnull id<ZAGCardDelegate>)delegate;
```


#### Card title
Returns the correct title for a given card
```objective-c
+ (nullable NSString *)titleForCard:(nonnull ZAGCard *)card;
```

#### Notifications
Force TAP delegate triggering
```objective-c
- (void)cardTapped;
```

#### Configurations
Updates the card with given object
```objective-c
- (void)refreshCard:(nullable id)object;
- (void)updateDefaultPositionY:(CGFloat)positionY;
```

#### Content
Return the card content on hold
```objective-c
- (nullable id)cardContent;
```

Returns the card initial height
```objective-c
- (CGFloat)cardDefaultHeight;
```

***

## Usage
1 Import the cards header
```objective-c
#import "ZAGCards.h"
```

2 Set a UIView class to a ZAGCard type

or

2b Alloc and init a ZAGCard object
```objective-c
ZAGCard *card = (ZAGCard *)[ZAGCard cardWithDelegate:self]; //The same init goes for all card types
[card setCenter:CGPointMake(x, y)]; //Set card position
[[self view] insertSubview:card belowSubview:<some view>]; //Insert the card to controller's view

```