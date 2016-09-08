```objective-c
@interface HistoryDetailViewController : ZAGFetchViewController
```

## Public static methods
Load controller from storyboard and setup it
```objective-c
+ (nullable HistoryDetailViewController *)detailControllerForMonth:(int)month andYear:(int)year;
```

## Public methods
Set month and year values
```objective-c
- (void)setUpMonth:(int)month andYear:(int)year;
```