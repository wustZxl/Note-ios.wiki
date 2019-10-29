### @property 属性  
[iOS@property属性相关总结](https://juejin.im/post/5cb585a76fb9a068726e19d1)   
`@property = ivar(实例变量) + getter + setter`   
##### 常用的特性关键字：
- 原子性（多线程管理）：`nonatomic` / `atomic`
- 存取方法： `readonly` / `readwrite`
- 内存管理： `retain` / `copy` / `assign`
- 强弱引用： `strong` / `weak` 

### self和下滑线区别 
self方法实际上是用了get和set方法间接调用，下划线是直接对变量操作。
- 使用self会使引用计数+1， _XXX不会使引用计数+1
- 使用self比较好，因为这样可以兼容懒加载，同时避免了使用下划线的时候忽略了self这个指针
- 在block中，下划线的方式容易造成循环引用，如果这个block是全局的（成员变量或者属性），那么在里面使用下划线会形成循环引用。
    - block的机制相当于一个VC，在block里面相当于是block调用了该VC，而VC又调用了block, 故会形成循环引用。
    - 且block中，下划线的方式会出现无法释放当前对象的情况，
    - 尽量用弱引用的方式，weakself.XXX 可以防止block里对self的循环引用

### Associated Objects
[Associated Objects 的实现原理](https://blog.leichunfeng.com/blog/2015/06/26/objective-c-associated-objects-implementation-principle/)

```
// 给对象添加关联对象，传入nil可以移除已有的关联对象
void objc_setAssociatedObject(id object, const void *key, id value, objc_AssociationPolicy policy);
// 用于获取关联对象
id objc_getAssociatedObject(id object, const void *key);
// 用于移除一个对象的所有关联对象
void objc_removeAssociatedObjects(id object);
```

### block嵌套引起的循环引用
#### 基础
- weakself：不增加self的引用计数，并且还可以使用它，所以它能防止循环引用（该释放就释放）
- strongself：在定义的区域内保证指向的内容不被释放，所以他用在确保代码执行的时候。（防止self变成nil，延迟self的生命）
- “引用循环”是指双向的强引用，那些单向的强引用

### UIScrollView代理: 
- scrollViewDidEndDragging 手指停止拖动到时候开始执行
- scrollViewDidEndDecelerating 手指离开屏幕后scrollview还会继续滚动一段时间直到停止后才会执行。

### tableView
##### 几种刷新机制
- self.tableview reloadData]; 刷新整个UITableView
- 局部刷新：
    - 注册notification的时候要注意是否需要在多个地方注册；
    - 

##### tableViewCell左滑事件
```
- (UISwipeActionsConfiguration *)tableView:(UITableView *)tableView trailingSwipeActionsConfigurationForRowAtIndexPath:(NSIndexPath *)indexPath;
```
cell尾部滑动事件

- 在action里面```[self.tableView setEditing:NO animated:YES];``` 即左滑删除时退出编辑模式
- 返回的action数组 ```actionsConfiguration.performsFirstActionWithFullSwipe = NO;``` 使其不支持滑动到顶部自动删除改行。

### 类型使用
- NSMutableAttributedString 给String添加 font, color等属性
- 与NSRange结合使用可以让一个string有不同的属性 
    - NSRange r1 = NSRangeFromString(str);
    - NSRange r2 = [str rangeOfString:str];

### NS_OPTIONS 与 NS_ENUM
参考[详解枚举NS_OPTIONS与NS_ENUM的区别与格式](https://www.jianshu.com/p/30f76a950604)
- 枚举命名尽量用系统的风格，比如枚举名为UIViewAutoresizing，具体的值为UIViewAutoresizingNone。简单来讲就是（枚举名+状态）
- 如果要实现一个变量保存多个枚举值，则用NS_OPTIONS
- 用NS_ENUM和NS_OPTIONS宏来定义枚举类型，并指明其底层数据类型。这样做可以确保枚举是用开发者所选的底层数据类型实现出来的，而不会采用编译器所选的类型。
- 在处理枚举类型的switch语句中不要实现default分支，这样的话，加入新的枚举值后，编译器就会提示开发者：switch语句并未处理所有枚举，便于避免漏掉加入的枚举逻辑
- 预留一个枚举值，用于扩展或者用于表示没有的情况。

### push和present的区别
* 基本区别
    * pushVC是导航控制器入栈的方式切换页面， 与popVC对应。
    * presentVC是模态切换的方式切换页面，与dismissVC对应。
* 对生命周期的影响
   - present
  ```  
   [self presentModalViewController:controller animated:YES];
		// self 不会调用dealloc自我销毁。
		// self.set 只会再第一次出现时调用ViewDidLoad加载，之后再执行该函数时只会调用：(void)viewWillAppear:(BOOL)animated;
   [self dismissModalViewControllerAnimated:YES];
		// self 会调用dealloc
		// self之下的一个Controller会调用(void)viewWillAppear:(BOOL)animated;
   ```
    - push

   ``` 
   [self.navigationController pushViewController:controller animated:YES];
   // 上层的ViewController会调用viewdidload.	 
   [self.navigationController popViewControllerAnimated:YES];
   // 上层的ViewController会调用dealloc
   ```

* A->B->C, 返回
    * present方法：present只能逐级返回，如果要返回到隔层的VC, 可以通过notification来通知返回。
    * push返回方法pop：
        * 直接返回上一层： [self.navigationController popViewControllerAnimated:YES];
        * 返回到某一层（指定）：[self.navigationController popToViewController:vcHome animated:YES];
        * 返回到根控制器： [self.navigationController popToRootViewControllerAnimated:YES]; 

### Associated Objects 关联对象
[Associated Objects 的实现原理](https://blog.leichunfeng.com/blog/2015/06/26/objective-c-associated-objects-implementation-principle/)
给我的感觉有点类似Category，对类的属性进行扩展，弥补了Category只能对方法进行扩展的缺陷。
```
// 给对象添加关联对象，传入nil可以移除已有的关联对象
void objc_setAssociatedObject(id object, const void *key, id value, objc_AssociationPolicy policy);
// 用于获取关联对象
id objc_getAssociatedObject(id object, const void *key);
// 用于移除一个对象的所有关联对象
void objc_removeAssociatedObjects(id object);
```