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

## Using Hidden Arguments

## Getting a Method Address