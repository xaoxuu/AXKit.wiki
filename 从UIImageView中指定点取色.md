[![](https://github.com/xaoxuu/AXKit/raw/master/resources/icons/header.png)](https://axkit.xaoxuu.com)



## ■ 引言

有时候我们可能会需要一个取色器，例如我的蓝牙灯项目，让用户从一个取色器中随意取色：

![](https://github.com/AesirTitan/UIImageView-GetColor/raw/master/Resources/2016-05-20%2021_00_39.gif)


那么如何从一个图片中取色呢？

Google一下就有答案[**Simple way to read pixel color values from an PNG image on the iPhone?**](http://stackoverflow.com/questions/3773245/simple-way-to-read-pixel-color-values-from-an-png-image-on-the-iphone)

这是核心代码（UIImage的Category），亲测可用，但是，这并不好用。

很多博客都直接转载或者copy过来，并没有加入自己的东西，

本文的目的，就是把它封装成一个安全好用的工具。



## ■ 导入ATKit 

**推荐CocoaPods方式，也可以下载[【源码】](https://github.com/AesirTitan/ATKit)手动导入**

```
pod 'ATKit'
```

**ATKit头文件**

```objective-c
// CocoaPods方式
#import <ATKit/ATKit.h>
// 手动方式
#import "ATKit.h"
```



## ■ 功能

### 1. 从指定点获取RGBA值（最原始最暴力的方法，不推荐用）

```objective-c
- (void)at_getRed:(nullable CGFloat *)red green:(nullable CGFloat *)green blue:(nullable CGFloat *)blue alpha:(nullable CGFloat *)alpha withPoint:(CGPoint)point;
```

方法的实现如下：

```objective-c
// get red green blue alpha with point
- (void)at_getRed:(nullable CGFloat *)red green:(nullable CGFloat *)green blue:(nullable CGFloat *)blue alpha:(nullable CGFloat *)alpha withPoint:(CGPoint)point{
    // ==================== [ filter ] ==================== //
    // frame of image
    const CGRect imageFrame = CGRectMake(0.0f, 0.0f,
                                         self.frame.size.width, self.frame.size.height);
    // Cancel if point is outside image coordinates
    if (!CGRectContainsPoint(imageFrame, point)) {
        return;
    }
    
    // ==================== [ function ] ==================== //
    // Create RGB color space
    const CGColorSpaceRef colorSpaceRGB  = CGColorSpaceCreateDeviceRGB();
    unsigned char pixelData[4] = { 0, 0, 0, 0 };
    CGContextRef context = CGBitmapContextCreate(pixelData,1,1,8,4,colorSpaceRGB,kCGImageAlphaPremultipliedLast | kCGBitmapByteOrder32Big);
    CGColorSpaceRelease(colorSpaceRGB);
    CGContextSetBlendMode(context, kCGBlendModeCopy);
    // Draw the pixel we are interested in onto the bitmap context
    CGContextTranslateCTM(context, -point.x, point.y- self.frame.size.height);
    CGContextDrawImage(context, imageFrame, self.image.CGImage);
    CGContextRelease(context);
    
    // Convert color values [0..255] to floats [0.0..1.0]
    *red   = (CGFloat)pixelData[0] / 255.0f;
    *green = (CGFloat)pixelData[1] / 255.0f;
    *blue  = (CGFloat)pixelData[2] / 255.0f;
    *alpha = (CGFloat)pixelData[3] / 255.0f;
    
}
```

前面说了，很多博客都是粗暴地copy了这一段核心代码，如果你想自己封装，拿走这一段代码就可以了。（UIImageView的Category）

调用起来是这样的：

```objective-c
// 已知imageView、point
CGFloat r,g,b,a;
[imageView at_getRed:&r green:&g blue:&b alpha:&a withPoint:point];
// 然后r/g/b/a就有了值
```

需要自己创建变量，然后把地址传进去，然后才能用。

### 2. 从指定点获取RGBA值，并在block中执行操作

加了一个block，调用起来就方便地多

```objective-c
- (void)at_getRGBAWithPoint:(CGPoint)point completion:(void(^)(CGFloat red,CGFloat green,CGFloat blue,CGFloat alpha))completion;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
[imageView at_getRGBAWithPoint:point completion:^(CGFloat red,CGFloat green,CGFloat blue,CGFloat alpha){
  // 在这里直接用red/green/blue/alpha
}];
```

优点是不需要自己创建变量，直接调用方法，在block回调里直接获得red/green/blue/alpha值。



##### ——但是，很多时候，我们用的取色器是圆形的，那么



### 3. 从圆形范围内的指定点获取RGBA值，并在block中执行操作

```objective-c
- (void)at_getRGBAFromCircleWithPoint:(CGPoint)point completion:(void (^)(CGFloat red,CGFloat green,CGFloat blue,CGFloat alpha))completion;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
[imageView at_getRGBAFromCircleWithPoint:point completion:^(CGFloat red,CGFloat green,CGFloat blue,CGFloat alpha){
  // 在这里直接用red/green/blue/alpha
}];
```

跟第2种调用方法一模一样，但是区别是超出圆形范围之后就不再执行block回调了，这是一种**安全**的做法。

如果不用block方式，那么即使超出了圆形范围，也一定会返回对应的rgba值，会造成不想要的后果。

block的回调机制巧妙地解决了这个问题。



##### ——但是，如果我想直接获得一个UIColor对象呢，跟获取RGBA一样有三种方法。



### 4. 从指定点获取UIColor对象（最原始最暴力的方法，不推荐用）

```objective-c
- (nullable UIColor *)at_getColorWithPoint:(CGPoint)point;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
UIColor *color = [imageView at_getColorWithPoint:point];
// 获得UIColor对象
```

由声明可以看出来，返回的值是一个可空类型，因此这跟第一种方法一样是**不安全**的。



### 5. 从指定点获取UIColor对象，并在block中执行操作

```objective-c
- (void)at_getColorWithPoint:(CGPoint)point completion:(void(^)(UIColor *color))completion;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
[imageView at_getColorWithPoint:point completion:^(UIColor *color){
  // 在这里直接用color
}];
```

这种方法比第4种要方便一些，如果超出UIImageView的时候就不执行block里的代码。



### 6. 从圆形范围内的指定点获取UIColor对象，并在block中执行操作

```objective-c
- (void)at_getColorFromCircleWithPoint:(CGPoint)point completion:(void (^)(UIColor *color))completion;
```

调用起来是这样的：

```objective-c
// 已知imageView、point
[imageView at_getColorFromCircleWithPoint:point completion:^(UIColor *color){
  // 在这里直接用color
}];
```

引言中的Demo用的就是这一种方法，在圆形取色器中取色，既方便又安全。
