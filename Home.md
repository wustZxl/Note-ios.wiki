# Note
- This is my first demo to enrich myself!
- In this demo, I am trying to use the technologies I have learned to build a note system, in which we can quickly write down note, and to write down some upcoming tasks. And it can also remind you to do the tasks on todo lists.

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
## Notification
## icon