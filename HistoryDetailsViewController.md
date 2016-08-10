```objective-c
@interface HistoryDetailsViewController : ZAGFetchViewController
```

Displays all refund entries for a specific month


***

## Public properties
```objective-c
@property (nonatomic, readwrite) int month;
@property (nonatomic, readwrite) int year;
@property (weak, nonatomic) IBOutlet UILabel *monthLB;
@property (weak, nonatomic) IBOutlet UILabel *amountLB;
@property (weak, nonatomic) IBOutlet UILabel *currencySymbolLB;
@property (weak, nonatomic) IBOutlet UIView *amountCountainer;
```

