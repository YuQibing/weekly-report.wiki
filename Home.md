2016.10.16
简单回顾C语言，开始学习Object-C ，了解Xcode 开发环境，了解面向对象思想。学习创建类（类包括申明和实现两部分），创建对象方法。
学习内容：
对象方法：1. 无形参格式： 方法类型符 (返回值类型) 方法名称   
对象方法的方法类型符是： -     类方法的方法类型符是： + 
自己创建一个类 实现对象方法的操作。

2016.10.17
1.知识点回顾
2.学习几种类：
1.NSString类：
NSString 对象创建：
(1)、通过字面量创建 NSString *str  =  @"xxxxxxx";
(2)、通过对象方法 NSString * str = [[NSString alloc]init];
                str = [str initWithUTF8String:”xxxxxx”];
    (3)、通过类方法创建对象：通过类名调用
        NSString * str = [NSString stringWithFormat:@”xxxxxx%d”,20];
    (4).NSString 对象中表示长度函数：
                    Long len = [str length];
2.BOOL类：实现了简单登录的用户名和密码的验证；
          	  注意点 ： 要进行用户名和密码的比较是否相匹配要用 
            If(  [username isEqualTo:@”xxxxxx”] && [password isEqualTo:@”xxxxx”]){
Return YES;
}else{return NO;}

3.对象与函数
4.对象和方法：对象在方法中可以进行连续的传递，对象可以作为返回值 
2016.10.18
1、封装：1.类是数据与功能的封装，数据就是成员变量，功能就是类方法或对象方法
         2.对数据的封装如果用@public 我们就失去管理这个属性的权限 所以用setter 和getter方法来进行数据封装 
2、依赖关系
3、关联关系

2016.10.19
1.知识点回顾
2.Self 关键字
3.多态使用（写了一个关于饲养员喂动物的例子，有多个对象，dog，cat）
4.继承 @interface 子类名： 父类名   子类继承父类中所有方法和成员变量
  使用父类指针指向子类对象的时候 这个指针调用的方法就是指向这个对象的方法

2016.10.20
学习内容：
1.@property 方法是setter 和getter 加强版  只需写 @property setAge：（int） age；
2.构造方法
3.@proterty练习
4.构造方法
5.私有方法
6.NSlog 增强 _FUNCTION__用来调试程序
7.    NSLog(@"当前方法名称：%s",__FUNCTION__);  下面调试两个关键字都没有了   NSLog(@"文件名称 %s",__FILE__);    NSLog(@"行号：%s",__LINE__);}
@end

2016.10.21
不打算学完所有的oc内容再去着手app
开始学习UI
1.简单的编写加减乘除计算器
2.了解常见属性
3.按钮的基本使用




下周计划：
了解并学习UI 内容
1.应用管理
2.UIscrollview
3.UITableView
4.自定义cell
5.做模拟qq聊天和好友列表数据；


