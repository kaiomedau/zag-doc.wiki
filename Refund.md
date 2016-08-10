## Public typedefs
### RefundStatus
Status of a refund
* **RSOpen** - refund waiting payment
* **RSPaid** - refund paid
* **RSRejected** - refund rejected

***

## Public constants
* **ZAGRefundTypeMoney** - Refund of type Money
* **ZAGRefundTypeDistance** - Refund of type Distance

***

## Refund
```objective-c
@interface Refund : NSManagedObject
```

## Public methods

Returns new refund
```objective-c
+ (nullable Refund *)refundWithAmount:(nonnull NSDecimalNumber *)amount type:(nullable NSString *)type project:(nullable Project *)project category:(nullable Category *)category receit:(nullable UIImage *)receit description:(nullable NSString *)description;
```

Returns entity name
```objective-c
+ (nonnull NSString *)entity;
```

Returns refund count
```objective-c
+ (int)count;
```

Returns the total yet not paid
```objective-c
+ (nonnull NSDecimalNumber *)openAmount;
```

Returns refund group containing total by month and year
```objective-c
+ (nullable RefundGroup *)amountByMonth:(int)month year:(int)year;
```

Returns last refund created
```objective-c
+ (nullable Refund *)lastRefund;
```

Returns the status of this refund
```objective-c
//Uses status and dateRefund attributes
- (RefundStatus)getStatus;
```

***

## Public typedefs
### RefundGroupStatus
Status of a refund group
* **RGSOpen** - All refunds in the group still open
* **RGSPaid** - All refunds in the group are paid
* **RGSUnderpayment** - Some refunds open and some paid

***

## RefundGroup
```objective-c
@interface RefundGroup : NSObject
```

## Public properties
```objective-c
@property (nonatomic, strong) NSDecimalNumber * amount;
@property (nonatomic, readwrite) RefundGroupStatus status;
@property (nonatomic, readwrite) int month;
@property (nonatomic, readwrite) int year;
```
