Versions
* modern：Objective-C 2.0；支持合成属性；“non-fragile”，改变类实例变量的位置信息，不需要！重新编译子类
* legacy：改变类实例变量的位置信息，需要重新编译子类

Platforms
* iPhone应用，OS X v10.5以及之后的64位程序使用modern Runtime
* OS X 32位 桌面应用 使用legacy Runtime