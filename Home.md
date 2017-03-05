[![](https://github.com/xaoxuu/AXKit/raw/master/resources/icons/header.png)](https://axkit.xaoxuu.com)


## ■ 框架简介

> iOS development kit for system class extensions
> 这是一个系统类的功能扩展和一些常用的控件封装，综合型开发工具包。


| 模块            | 描述                       |
| ------------- | ------------------------ |
| ATFoundation  | Foundation 的扩展和增强        |
| ATProgressHUD | 一个简单易用的提示框               |
| ATCarousel    | 轮播图                      |
| ATDrawer      | 侧滑手势框架                   |
| ATTabBar      | 可滑动的TabBar(目前只有顶部TabBar) |


## ■ 安装

- CocoaPods 方式

```
1. 在Podfile中添加 `pod 'ATKit'` 。
2. 执行 `pod install` 或者 `pod update` 。
3. 导入头文件 `<ATKit/ATKit.h>` 。
```


- 静态库方式

```
1. 下载所有源码。
2. 把 `ATKit/Products/ATKit.framework` 添加到项目中。
3. 如果项目中第一次使用静态库，需要在target的Build Setting中
   搜索`Other Linker Flags`
   为`Other Linker Flags`添加`-ObjC` 。
4. 导入头文件 `<ATKit/ATKit.h>` 。
```


- 手动导入

```
1. 下载所有源码。
2. 删除 `ATKit` 文件夹下的 `Info.plist` 文件，并把  `ATKit` 文件夹所有源码拖入项目中。
3. 导入头文件 `"ATKit.h"` 。
```





## ■ 反馈

如果您在使用中发现BUG请[点击这里](https://github.com/AesirTitan/ATKit/issues/1)反馈给开发者，谢谢~