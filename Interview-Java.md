# 1.面向对象编程的特征有哪些方面？
封装、继承、多态。
* 封装：最常见的是把属性私有化封装在一个类里面，只能通过方法去访问。
* 继承：子类继承父类，从而继承了父类的方法和属性。
* 多态：父类引用指向子类对象，并且有继承，有重写。
# 2.Java的数据类型都有什么？
![](https://img-blog.csdn.net/20181007104546577?watermark/2/text/aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzIxMDQ2OTY1/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70)
# 3.&和&&的区别
作为逻辑与， &和&&分别表示长路与和短路与
* 长路与：两侧都会被运算
* 短路与：只要第一个是false，第二个就不进行运算了
# 4.重载（Overload）和重写（Override）的区别？
* 方法重载发生在一个类中，方法名称相同，参数类型或个数不同（返回值类型可以相同也可以不同，只有返回值类型不同不构成重载）的方法构成重载。
* 方法重写发生在子类与父类之间，方法名称相同、参数类型和个数相同，返回值类型和声明异常的类型，子类小于等于父类，访问权限，子类大于等于父类。
# 5.==和equals的区别？
* ==，一般用来比较基本数据类型是否相同，如果用来比较引用数据类型，则是比较两个对象在堆内存中所处地址是否相等。
* equals,用来判断引用数据类型的值是否相同，如果没有被重写过，其与==等价
# 6.抽象类和接口的区别？
* 关键字：抽象类为abstract class,接口为interface
* 组成：抽象类为构造、普通、抽象、静态方法，以及常量和变量,接口为抽象方法、全局常量（JDK1.8以后可以有扩展方法）
* 子类使用：抽象类为class 子类 extends 抽象类,接口为class 子类 implements 接口,接口,...
* 关系：抽象类可以实现多个接口,接口不能够继承抽象类
* 权限：抽象类可以使用全部权限,接口只能使用public权限
* 限制：抽象类有单继承局限,接口没有单继承局限
# 7.String、StringBuffer、StringBuilder的区别？
* String的内容一旦声明则不可改变，而StringBuffer、StringBuilder声明的内容可以改变
* StringBuffer类中提供的方法都是同步方法，是线程安全的。而StringBuilder类中提供的方法都是异步方法，是线程不安全的
# 8.throw和throws的区别？
* throw指的是在方法之中人为的抛出一个异常类对象
* throws指的是在方法的声明上使用，表示此方法在调用时必须处理异常
# 9.final, finally, finalize的区别？
* final修饰类,表示该类不能被继承;修饰方法,表示该方法不能被重写;修饰基本类型变量,表示该变量只能被赋值一次;修饰引用 表示该引用只有一次指向对象的机会
* finally是用于异常处理，无论是否有异常抛出，都会执行
* finalize是Object的方法，所有类都继承了该方法。 当一个对象满足垃圾回收的条件，并且被回收的时候，其finalize()方法就会被调用
# 10.RuntimeException和Exception的区别？列举出常见的RuntimeException
* RuntimeException是Exception的子类；使用Exception定义的异常必须要进行处理，而RuntimeException定义的异常可以选择性处理
* 常见的RuntimeException有：NullPointerException 空指针异常；ArithmeticException 算术异常，比如除数为零；ClassCastException 类型转换异常；IndexOutOfBoundsException 索引越界异常；IllegalArgumentException 非法参数异常
# 11.enum和Enum的区别？
* enum是一个关键字,Enum是一个抽象类
* 使用了enum定义的枚举就相当于一个类继承了Enum这个抽象类
# 12.说出ArrayList,Vector,LinkedList的区别？
* ArrayList和Vector都继承了抽象类AbstractList，但是Vector是线程安全的，而ArrayList是非线程安全的
* ArrayList是数组结构，所以定位很快，但是插入和删除很慢；LinkedList 是双向链表结构，所以插入和删除很快，但是定位很慢
# 13.说出HashSet和TreeSet的区别？
* HashSet是哈希表实现的,HashSet中的数据是无序的，可以放入null值
* TreeSet是二差树实现的,Treeset中的数据是自动排好序的，不允许放入null值
# 14.说出List和Set的区别？
* List是有顺序的，并且可以重复
* Set是无序的，不可以重复
# 15.说说HashMap、TreeMap和Hashtable的区别？
* TreeMap数据是有序的，HashMap和Hashtable数据是无序的。
* Hashtable的方法是同步的，HashMap的方法不是同步的。
# 16.Java中的IO流都有哪些？
Java中所有的流都是基于字节流，所以有输入输出流InputStream和OutputStream；基于字节流又有字符输入输出流，即Reader和Writer。
进一步还有缓冲流（BufferedReader、BufferedWriter）、转换流（InputStreamReader、OutputStreamWriter）、对象流、数据流等等
# 17.Java中多线程的实现方式有哪些？
* 继承Thread类，重写run方法，调用start方法启动线程
* 实现Runnable接口，重写run方法，调用Thread类的start方法启动线程
* 实现Callable接口，重写call方法，该方法带有返回值，调用Thread类的start方法启动线程
# 18.Java中sleep和wait方法有什么区别？
* sleep是Thread类的方法,wait是Object类中定义的方法,它们都可以造成线程阻塞
* sleep是睡眠当前线程，线程会占用当前对象,wait则是等待，临时释放对当前对象的占用，使得其他线程有机会占用该对象
# 19.JDK 和 JRE 有什么区别？
* JRE是Java Runtime Environment的缩写，顾名思义是java运行时环境，包含了java虚拟机，java基础类库。是使用java语言编写的程序运行所需要的软件环境，是提供给想运行java程序的用户使用的
* JDK是Java Development Kit的缩写，顾名思义是java开发工具包，是程序员使用java语言编写java程序所需的开发工具包，是提供给程序员使用的。JDK包含了JRE。
# 20.请解释Comparable和Comparator的区别？
* Comparable和Comparator都是对象的比较器
* Comparable用于在一个类定义时实现的接口，使用compareTo方法定义对象比较规则
* Comparator专门用于定义指定类的比较规则，相对灵活，使用compare方法定义对象比较规则
# 21.java中的notify和notifyAll有什么区别？
* notify和notifyAll都是Object对象用于通知处在等待该对象的线程的方法
* notify只随机唤醒一个wait线程，notifyAll唤醒所有wait线程
# 22.Iterator怎么使用？有什么特点？
* Iterator是Java中的迭代器，可以用来遍历集合
* 推荐使用Iterator进行集合遍历，能够将遍历序列的操作和序列底层相分离,foreach底层就是根据Iterator实现的简化操作
# 23.Iterator和ListIterator有什么区别？
* ListIterator是Iterator的子接口，ListIterator只能应用于list遍历
* Iterator只能够从前向后进行遍历，而ListIterator不仅能够从前向后进行遍历，而且还可以从后向前遍历