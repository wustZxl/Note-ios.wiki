# Note
- This is my first demo to enrich myself!
- In this demo, I am trying to use the technologies I have learned to build a note system, in which we can quickly write down note, and to write down some upcoming tasks. And it can also remind you to do the tasks on todo lists.

## @property 属性  
[iOS@property属性相关总结](https://juejin.im/post/5cb585a76fb9a068726e19d1)   
`@property = ivar(实例变量) + getter + setter`   
#### 常用的特性关键字：
##### 原子性（多线程管理）：`nonatomic` / `atomic`
##### 存取方法： `readonly` / `readwrite`
##### 内存管理： `retain` / `copy` / `assign`
##### 强弱引用： `strong` / `weak` 

## UITabBar
#### image大小
尝试用imageInsets的方法，还是没办法改变图片大小，于是在网上找到了这种方法，done.

```
- (UIImage *)reSizeImage:(UIImage *)image toSize:(CGSize)reSize
{
    UIGraphicsBeginImageContext(CGSizeMake(reSize.width, reSize.height));
    [image drawInRect:CGRectMake(0, 0, reSize.width, reSize.height)];
    UIImage *reSizeImage = UIGraphicsGetImageFromCurrentImageContext();
    UIGraphicsEndImageContext();
    return reSizeImage;
}
```

## UIAlertViewController

```
    // get tabBarcontroller in UITabBar object.
    id delegate = [UIApplication sharedApplication].delegate; 
    UITabBarController *tabBarController = [delegate tabBarController];

    [tabBarController.selectedViewController presentViewController:alertController animated:YES completion:nil];
```
## KVO
We cannot redefine the tabBar directly, so use KVO mechanism.

```
    // 利用KVO来使用自定义的tabBar
    [self setValue:[[MSCustomTabBar alloc] init] forKey:@"tabBar"];
```

## Lottie
目前的Lottie只支持swift，需要用前面OC的历史版本。
可以用Pod安装Lottie

## Masonry
1. [iOS自动布局——Masonry详解](https://juejin.im/post/5bd7d1cbe51d454372525f2f)  
2. [Masonry详细使用](https://juejin.im/post/5ac34f9351882555867f9f12)
3. [Masonry源码](https://github.com/SnapKit/Masonry)

Masonry安装参考文献1,基本使用参考文献1和2，

## UIColor
[iOS 常用RGB十六进制颜色设置的宏定义、方法](https://www.jianshu.com/p/5921a20ae908)

## Notification
## icon