## Associated Objects
[Associated Objects 的实现原理](https://blog.leichunfeng.com/blog/2015/06/26/objective-c-associated-objects-implementation-principle/)

```
// 给对象添加关联对象，传入nil可以移除已有的关联对象
void objc_setAssociatedObject(id object, const void *key, id value, objc_AssociationPolicy policy);
// 用于获取关联对象
id objc_getAssociatedObject(id object, const void *key);
// 用于移除一个对象的所有关联对象
void objc_removeAssociatedObjects(id object);
```