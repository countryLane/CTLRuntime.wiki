>讲解消息表达式如何转换为objc_msgSend调用

## objc_msgSend
直到runtime，消息和方法实现才绑定  
`[receiver message]  ==>  objc_msgSend(receiver, selector)`  
`[receiver message:arg1 ...]  ==>  objc_msgSend(receiver, selector, arg1, ...)`

objc_msgSend为动态绑定所做的事情：  
* 首先找到selector对应的程序
* 然后调用所找到的程序，传入receiver和所有参数
* 最后把这个程序的返回值作为自己的返回值

>【注意】编译器会自行生成调用messaging function的代码，自己不要直接在代码中调用

messaging的关键在于编译器为每一个类和对象构建的数据结构，包含下面2个必要部分：  
* 指向父类的指针
* 类的调度表。这个表把方法selectors和类方法具体的内存地址关联起来

>【注意】尽管isa指针不完全是objective-c语言的一部分，但它是一个对象在Rumtime系统中运行所必须的。一个对象需要有objc_object结构体所拥有的每一个字段。然而，你几乎永远不用创建自己的根对象，因为从NSObject和NSProxy继承而来的对象已经自动包含了isa变量。

![Messaging Framework](https://developer.apple.com/library/ios/documentation/Cocoa/Conceptual/ObjCRuntimeGuide/Art/messaging1.gif)

当一个消息发送到一个对象，messaging会在对象的isa指针所指向的类结构体的调度表中，查找方法selector。如果找不到selector，objc_msgSend会按照这个类结构体指向父类指针，在父类中继续查找selector，就这样连续地向上层寻找，直到NSObject类，一旦中途找到这个selector，objc_msgSend会调用类调度表中selector对应的方法，并将接收到的数据传递给它。这就是为什么方法具体实现在放在runtime确定—动态绑定。
为了提升messaging过程的速度，runtime系统将已经使用过的selectors和对应的方法缓存起来。每个类有一个单独的缓存，其中既包含了继承而来的方法的selectors，又包含那些自身定义的方法的selectors。在查找调度表之前，通常先在类的方法缓存中查找（理论依据：使用过的方法可能会再次被使用）。如果这个方法的selector在缓存中，那么messaging仅仅比函数调用慢一点点。

## Using Hidden Arguments
当objc_msgSend找到selector对应的函数实现时，还传入了2个隐藏实参:

1. receiver
2. selector

之所以称之为隐藏，是因为这2个参数并不是声在定义函数的源代码中，它们是在代码已经编译完成后插入的。这2个参数分别是，self代表接收消息的对象，_cmd代表selector。self是函数定义中使用接收消息的对象的实例变量的途径。

## Getting a Method Address

唯一绕开动态绑定的方法是获取到方法地址并直接像函数一样调用。有种case可能适合使用这个方式：当一个方法被调用多次，希望避免每次都messaging。通过NSObject的方法methodForSelector: 可以获取方法实现的函数指针。

>【注意】methodForSelector：需要谨慎处理它返回的指针

```objectivec
void (*setter)(id, SEL, BOOL)；
int i;
setter = (void (*)(id, SEL, BOOL))[target methodForSelector:@selector(setFilled:)];
for ( i = 0 ; i < 1000 ; i++ )
    setter(targetList[i], @selector(setFilled:), YES);
```

正如[[Using Hidden Arguments|https://github.com/countryLane/CTLRuntime/wiki/Messaging#using-hidden-arguments]]所述，前2个参数是self和_cmd。

>【注意】methodForSelector：方法是Cocoa runtime提供的，并不是Objective-C语言本身提供。 