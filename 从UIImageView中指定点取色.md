[![](https://github.com/xaoxuu/AXKit/raw/master/resources/icons/header.png)](https://axkit.xaoxuu.com)


> 相关资料：
> [Simple way to read pixel color values from an PNG image on the iPhone?](http://stackoverflow.com/questions/3773245/simple-way-to-read-pixel-color-values-from-an-png-image-on-the-iphone)

## 使用场景

有时候我们可能会需要一个取色器，例如我的蓝牙灯项目，让用户从一个取色器中随意取色：

![](https://github.com/AesirTitan/UIImageView-GetColor/raw/master/Resources/2016-05-20%2021_00_39.gif)

那么如何从一个图片中取色呢？你可能会百度、或者Google到一些资料，不过代码似乎都是一样的一段，来自[Stack Overflow](http://stackoverflow.com/questions/3773245/simple-way-to-read-pixel-color-values-from-an-png-image-on-the-iphone)（本文末附有源码）。

从使用者的角度考虑，我只想告诉你（API）坐标，你给我返回UIColor。于是我确定了接口：

```objective-c
/**
 从圆形范围内的指定点获取UIColor对象，并在block中执行操作

 @param point      指定坐标点
 @param completion 取色完成后执行的block
 */
- (void)ax_getColorFromCircleWithPoint:(CGPoint)point completion:(void (^)(UIColor *color))completion;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
[imageView ax_getColorFromCircleWithPoint:point completion:^(UIColor *color){
  // 在这里直接用color
}];
```

因为取色板一般是圆形的，如果坐标点超出了圆形但依然在imageView的frame内，可能会返回一些用户不期望的结果，用block巧妙地解决了这一问题，超出范围就不再有回调。

如果你对这种封装感兴趣，请看下面详细内容。



## 导入AXKit 

推荐CocoaPods方式，也可以下载[【源码】](https://github.com/xaoxuu/AXKit)手动导入

```ruby
pod 'AXKit'
```

AXKit头文件

```objective-c
// CocoaPods方式
#import <AXKit/AXKit.h>
// 手动方式
#import "AXKit.h"
```



## 接口功能详解

### 1. 从指定点获取RGBA值（最原始最暴力的方法，不推荐用）

```objective-c
- (void)ax_getRed:(nullable CGFloat *)red green:(nullable CGFloat *)green blue:(nullable CGFloat *)blue alpha:(nullable CGFloat *)alpha withPoint:(CGPoint)point;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
CGFloat r,g,b,a;
[imageView ax_getRed:&r green:&g blue:&b alpha:&a withPoint:point];
// 然后r/g/b/a就有了值
```

需要自己创建变量，然后把地址传进去，然后才能用。

### 2. 从指定点获取RGBA值，并在block中执行操作

加了一个block，调用起来就方便地多

```objective-c
- (void)ax_getRGBAWithPoint:(CGPoint)point completion:(void(^)(CGFloat red,CGFloat green,CGFloat blue,CGFloat alpha))completion;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
[imageView ax_getRGBAWithPoint:point completion:^(CGFloat red,CGFloat green,CGFloat blue,CGFloat alpha){
  // 在这里直接用red/green/blue/alpha
}];
```

优点是不需要自己创建变量，直接调用方法，在block回调里直接获得red/green/blue/alpha值。



##### ——但是，很多时候，我们用的取色器是圆形的，那么



### 3. 从圆形范围内的指定点获取RGBA值，并在block中执行操作

```objective-c
- (void)ax_getRGBAFromCircleWithPoint:(CGPoint)point completion:(void (^)(CGFloat red,CGFloat green,CGFloat blue,CGFloat alpha))completion;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
[imageView ax_getRGBAFromCircleWithPoint:point completion:^(CGFloat red,CGFloat green,CGFloat blue,CGFloat alpha){
  // 在这里直接用red/green/blue/alpha
}];
```

跟第2种调用方法一模一样，但是区别是超出圆形范围之后就不再执行block回调了，这是一种**安全**的做法。

如果不用block方式，那么即使超出了圆形范围，也一定会返回对应的rgba值，会造成不想要的后果。

block的回调机制巧妙地解决了这个问题。



##### ——但是，如果我想直接获得一个UIColor对象呢，跟获取RGBA一样有三种方法。



### 4. 从指定点获取UIColor对象（最原始最暴力的方法，不推荐用）

```objective-c
- (nullable UIColor *)ax_getColorWithPoint:(CGPoint)point;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
UIColor *color = [imageView ax_getColorWithPoint:point];
// 获得UIColor对象
```

由声明可以看出来，返回的值是一个可空类型，因此这跟第一种方法一样是**不安全**的。



### 5. 从指定点获取UIColor对象，并在block中执行操作

```objective-c
- (void)ax_getColorWithPoint:(CGPoint)point completion:(void(^)(UIColor *color))completion;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
[imageView ax_getColorWithPoint:point completion:^(UIColor *color){
  // 在这里直接用color
}];
```

这种方法比第4种要方便一些，如果超出UIImageView的时候就不执行block里的代码。



### 6. 从圆形范围内的指定点获取UIColor对象，并在block中执行操作

```objective-c
- (void)ax_getColorFromCircleWithPoint:(CGPoint)point completion:(void (^)(UIColor *color))completion;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
[imageView ax_getColorFromCircleWithPoint:point completion:^(UIColor *color){
  // 在这里直接用color
}];
```

引言中的Demo用的就是这一种方法，在圆形取色器中取色，既方便又安全。







## 附：Stack Overflow 源码：

```objective-c
#import <CoreGraphics/CoreGraphics.h>

#import "UIImage+ColorAtPixel.h"

@implementation UIImage (ColorAtPixel)

- (UIColor *)colorAtPixel:(CGPoint)point {
    // Cancel if point is outside image coordinates
    if (!CGRectContainsPoint(CGRectMake(0.0f, 0.0f, self.size.width, self.size.height), point)) {
        return nil;
    }


    // Create a 1x1 pixel byte array and bitmap context to draw the pixel into.
    // Reference: http://stackoverflow.com/questions/1042830/retrieving-a-pixel-alpha-value-for-a-uiimage
    NSInteger pointX = trunc(point.x);
    NSInteger pointY = trunc(point.y);
    CGImageRef cgImage = self.CGImage;
    NSUInteger width = CGImageGetWidth(cgImage);
    NSUInteger height = CGImageGetHeight(cgImage);
    CGColorSpaceRef colorSpace = CGColorSpaceCreateDeviceRGB();
    int bytesPerPixel = 4;
    int bytesPerRow = bytesPerPixel * 1;
    NSUInteger bitsPerComponent = 8;
    unsigned char pixelData[4] = { 0, 0, 0, 0 };
    CGContextRef context = CGBitmapContextCreate(pixelData,
                                                 1,
                                                 1,
                                                 bitsPerComponent,
                                                 bytesPerRow,
                                                 colorSpace,
                                                 kCGImageAlphaPremultipliedLast | kCGBitmapByteOrder32Big);
    CGColorSpaceRelease(colorSpace);
    CGContextSetBlendMode(context, kCGBlendModeCopy);

    // Draw the pixel we are interested in onto the bitmap context
    CGContextTranslateCTM(context, -pointX, -pointY);
    CGContextDrawImage(context, CGRectMake(0.0f, 0.0f, (CGFloat)width, (CGFloat)height), cgImage);
    CGContextRelease(context);

    // Convert color values [0..255] to floats [0.0..1.0]
    CGFloat red   = (CGFloat)pixelData[0] / 255.0f;
    CGFloat green = (CGFloat)pixelData[1] / 255.0f;
    CGFloat blue  = (CGFloat)pixelData[2] / 255.0f;
    CGFloat alpha = (CGFloat)pixelData[3] / 255.0f;
    return [UIColor colorWithRed:red green:green blue:blue alpha:alpha];
}

@end
```
