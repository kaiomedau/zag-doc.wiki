```objective-c
@interface ContainerViewController : ZAGViewController
```

Responsible for holding the two main controllers of ZAG app, the `InputViewController` and the `HistoryViewController`

## Public constants
* **ZAG_PAGE_INPUT** - Input view controller page
* **ZAG_PAGE_HISTORY** - History view controller page

***

## Public methods
Slides swipeContainer to given `ZAG_PAGE_<PAGE>`
```objective-c
- (void)slideToPage:(nonnull NSNumber *)page;
```