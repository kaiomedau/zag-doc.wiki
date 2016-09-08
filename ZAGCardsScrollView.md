## ZAGCardsScrollViewDelegate
```objective-c
@protocol ZAGCardsScrollViewDelegate <NSObject>
```

### Optional methods
```objective-c
- (void)cardsScrollDidPassBottomLimit;
- (void)cardsScrollDidResignBottomLimit;
```

***

## ZAGCardsScrollView
```objective-c
@interface ZAGCardsScrollView : UIScrollView
```

***

### Public properties
```objective-c
@property (nonatomic, weak, nullable) id<ZAGCardDelegate> cardsDelegate;
@property (nonatomic, weak, nullable) id<ZAGCardsScrollViewDelegate> scrollDelegate;
```

***

### Public methods
#### Configurations
Set bottom max margin
```objective-c
- (void)setBottomMargin:(CGFloat)margin;
```

#### Card Collection
Return the cards collection
```objective-c
- (nonnull NSMutableArray *)cards;
```

Returns the current cards count
```objective-c
- (int)cardsCount;
```

```objective-c
Returns the selected card
- (nullable ZAGCard *)currentCard;
```

Add all needed cards
```objective-c
- (void)addObligatoryCards;
```

#### Cards
Return existing card of class or nil
```objective-c
- (nullable ZAGCard *)getCardOfClass:(nonnull Class)classObj;
```

Create card of given type
```objective-c
- (nonnull ZAGCard *)card:(nonnull Class)class withContent:(nullable id)content animated:(BOOL)animated;
```

Remove card of given class
```objective-c
- (void)removeCard:(nonnull Class)class animated:(BOOL)animated;
```

#### Card actions
```objective-c
- (void)hideCards;
- (void)showCards;
- (void)resetSelectedCard;
- (void)removeCurrentCards;
- (void)stackCurrentCards;
- (void)stackAndRemoveCardsWithStepBlock:(void(^ _Nullable)(float cardCenterY, float delayNeeded))step andCompletionBlock:(void(^ _Nullable)(void))completion;
```

#### Scroll
```objective-c
- (void)lockScroll:(BOOL)lock;
- (void)scrollToLastCardAnimated:(BOOL)animated;
- (void)scrollToCard:(nonnull ZAGCard *)card animated:(BOOL)animated;
- (void)scrollScrollCardsToTopAnimated:(BOOL)animated withCompletionBlock:(void(^)(void))completion;
- (CGFloat)getCardGlobalPositionY:(nonnull ZAGCard *)card;
- (BOOL)getCardsOverBottomLimitStatus;
```

#### Helpers
Return the cardAmount if exists
```objective-c
- (nullable ZAGCardAmount *)getCardAmount;
```
```objective-c
- (nullable ZAGCardAmount *)getOrCreateCardAmount;
```

#### Refund actions
```objective-c
- (void)displayRefund:(nonnull Refund *)refund;
```


