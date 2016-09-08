```objective-c
@interface ZAGUAnimation : ZAGUtility
```

## Public static methods
Animates stroke from 0 to 1
```objective-c
+ (void)strokeEnd:(nonnull CAShapeLayer *)layer duration:(float)duration completion:(void(^ _Nullable)(void))completion;
```
Animates stroke with given params
```objective-c
+ (void)strokeEnd:(nonnull CAShapeLayer *)layer from:(float)from to:(float)to duration:(float)duration delay:(float)delay completion:(void(^ _Nullable)(void))completion;
```