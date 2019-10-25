### @property 属性  
[iOS@property属性相关总结](https://juejin.im/post/5cb585a76fb9a068726e19d1)   
`@property = ivar(实例变量) + getter + setter`   
#### 常用的特性关键字：
##### 原子性（多线程管理）：`nonatomic` / `atomic`
##### 存取方法： `readonly` / `readwrite`
##### 内存管理： `retain` / `copy` / `assign`
##### 强弱引用： `strong` / `weak` 

### self和下滑线区别 
self方法实际上是用了get和set方法间接调用，下划线是直接对变量操作。
- 使用self会使引用计数+1， _XXX不会使引用计数+1
- 使用self比较好，因为这样可以兼容懒加载，同时避免了使用下划线的时候忽略了self这个指针
- 在block中，下划线的方式容易造成循环引用，如果这个block是全局的（成员变量或者属性），那么在里面使用下划线会形成循环引用。
    - block的机制相当于一个VC，在block里面相当于是block调用了该VC，而VC又调用了block, 故会形成循环引用。
    - 且block中，下划线的方式会出现无法释放当前对象的情况，
    - 尽量用弱引用的方式，weakself.XXX 可以防止block里对self的循环引用

### block嵌套引起的循环引用
#### 基础
- weakself：不增加self的引用计数，并且还可以使用它，所以它能防止循环引用（该释放就释放）
- strongself：在定义的区域内保证指向的内容不被释放，所以他用在确保代码执行的时候。（防止self变成nil，延迟self的生命）
- “引用循环”是指双向的强引用，那些单向的强引用