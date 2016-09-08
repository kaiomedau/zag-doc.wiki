## Public typedefs
### RefundStatus
Status of a refund
* **RSOpen** - refund waiting payment
* **RSPaid** - refund paid
* **RSRejected** - refund rejected

***

## Public constants
* **ZAGRefundTypeKey** - Refund type key
* **ZAGRefundTypeMoney** - Refund of type Money
* **ZAGRefundTypeDistance** - Refund of type Distance

***

## Refund
```objective-c
@interface Refund : ZAGNSManagedObject
```

## CoreData Properties
```objective-c
@property (nullable, nonatomic, retain) NSDecimalNumber *amount;
@property (nullable, nonatomic, retain) NSString *attachment;
@property (nullable, nonatomic, retain) NSString *comment;
@property (nullable, nonatomic, retain) NSDate *dateCreate;
@property (nullable, nonatomic, retain) NSDate *dateDelivery;
@property (nullable, nonatomic, retain) NSDate *dateRefund;
@property (nullable, nonatomic, retain) NSDate *dateUpdate;
@property (nullable, nonatomic, retain) NSNumber *id;
@property (nullable, nonatomic, retain) NSNumber *month;
@property (nullable, nonatomic, retain) NSString *rejectionReason;
@property (nullable, nonatomic, retain) NSString *status;
@property (nullable, nonatomic, retain) NSString *type;
@property (nullable, nonatomic, retain) NSString *uuid;
@property (nullable, nonatomic, retain) NSNumber *year;
@property (nullable, nonatomic, retain) NSDate *dateDelete;
@property (nullable, nonatomic, retain) Category *category;
@property (nullable, nonatomic, retain) Project *project;
```

## Public static methods
Create and return new refund
```objective-c
+ (nullable Refund *)refundWithAmount:(nonnull NSDecimalNumber *)amount type:(nullable NSString *)type project:(nullable Project *)project category:(nullable Category *)category receit:(nullable UIImage *)receit description:(nullable NSString *)description;
```

Update and return refund
```objective-c
+ (nonnull Refund *)updateRefund:(nonnull Refund *)refund amount:(nonnull NSDecimalNumber *)amount type:(nullable NSString *)type project:(nullable Project *)project category:(nullable Category *)category receit:(nullable UIImage *)receit description:(nullable NSString *)description status:(nullable NSString *)status;
```

Returns the total yet not paid
```objective-c
+ (nullable NSDecimalNumber *)openCurrencyValue;
```

Return values by period
```objective-c
+ (nullable NSDecimalNumber *)openCurrencyValueByMonth:(int)month andYear:(int)year;
+ (nullable NSDecimalNumber *)toReceiveCurrencyValueByMonth:(int)month andYear:(int)year;
+ (nullable NSDecimalNumber *)paidCurrencyValueByMonth:(int)month andYear:(int)year;
+ (nullable NSDecimalNumber *)rejectedCurrencyValueByMonth:(int)month andYear:(int)year;
```

Return the first refund from given year
```objective-c
+ (nullable Refund *)firstRefundByYear:(int)year;
```

Returns all refunds by a given year
```objective-c
+ (nullable NSArray *)refundsByYear:(int)year;
```

## Public methods
Flag refund as deleted
```objective-c
- (void)setAsDeleted;
```

Return the status of a refund
```objective-c
- (RefundStatus)getStatus;
- (BOOL)isRejected;
- (BOOL)isDistanceType;
- (BOOL)canBeUpdated;
```

Returns the actual refund MONEY value
```objective-c
- (nullable NSDecimalNumber *)refundValue;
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