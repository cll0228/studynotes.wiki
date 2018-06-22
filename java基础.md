# 1. 基础知识：
### 1. 集合类：List和Set比较，各自的子类比较（ArrayList，Vector，LinkedLIST，HashSet，TreeSet）
* list和set都是集合接口
* List允许存储重复值，Set不允许存储重复值
* ArrayList是基于数组实现的，数组有角标，查询比较快，空间存储是连续的，所以增删效率比较地，反之LinkedList是基于链表
实现的，而链表空间存储是散列的，所以增删效果比较好,Vector的每个方法都添加了synchronized方法，所以是线程安全的，但是各种操作效率都很低
* HashSet是存放的不重复元素，但是是无顺序的，用到是散列函数，所以存取效率很快，LinkedHashSet底层是LinkedHashMap，可以按照数据的存储速度访问存储的数据
* TreeSet底层是TreeMap，按照数据的自然顺序排序
### 详解ArrayList
底层使用数组，相当于动态数组，非线程安全，初始化大小为10，但是只有在王集合里面添加元素的时候才会给集合设置大小，按照1.5倍扩容，按照
newSize = oldSize+(oldSize>>1)的方法扩容
### 2. HashMap的底层实现，ConcurrentHashMap的底层实现
* HashMap实现是数组entry+链表+数的方式，初始化长度16，加载因子0.75，当put一个值的时候，根据key.hashcode()方法对大小取模，找到在数组中的位置，当有冲突的时候，该元素所在的位置就已链表的形式存储，后进来的元素放在链表的头部
### 3. 如何实现hashMap的顺序存取，可以参考LinkedHashMap的底层实现
### 4. HashTable和ConcurrentHashMap的区别
### 5. String，StringBuffer，StringBuilder的区别
### 6. Object的方法有哪些，比如wait方法，为什么会有
### 7. wait和sleep的区别，必须理解
### 8. jvm的内存结构，jvm的算法
### 9. 强引用，软引用和弱引用的区别
### 10. 数组在内存中如何分配
### 11. 用过哪些设计模式，手写一个（除单利模式外）
### 12. springmvc的核心是什么，请求的流程是怎么处理的，控制反转是怎么实现的
### 13. spring里面的aop的原理是什么
### 14. mybatis如何处理结果集
### 15. java的多态表现在那里
### 16. 接口有什么作用
### 17. 说说http，https的协议
### 18. tcp/ip协议族
### 19. osi五层网络协议
### 20. tcp，udp区别
### 21. 用过哪些加密算法：堆成加密，非堆成加密算法
### 22. 说说tcp三次握手，四次握手
### 23. cookie和seesion的区别，分布式环境怎么保存用户状态
### 24. 写一段栈溢出，堆溢出的代码
### 25. ThreadLocal可以用来共享数据吗