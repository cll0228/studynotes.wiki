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
* HashMap实现是数组entry+链表+数的方式，初始化长度16，加载因子0.75，当put一个值的时候，根据key.hashcode()方法对大小取模，找到在数组中的位置，当有冲突的时候，该元素所在的位置就已链表的形式存储，后进来的元素放在链表的头部,当get值的时候，根据hashcode方法，再根据key.equals方法查找元素，为什么初始化长度为16呢？因为16的长度是2的整数次幂，能提高可以的均匀分布率，提高查询效率
> 看下图，左边两组是数组长度为16（2的4次方），右边两组是数组长度为15。两组的hashcode均为8和9，但是很明显，当它们和1110“与”的时候，产生了相同的结果，也就是说它们会定位到数组中的同一个位置上去，这就产生了碰撞，8和9会被放到同一个链表上，那么查询的时候就需要遍历这个链表，得到8或者9，这样就降低了查询的效率。同时，我们也可以发现，当数组长度为15的时候，hashcode的值会与14（1110）进行“与”，那么最后一位永远是0，而0001，0011，0101，1001，1011，0111，1101这几个位置永远都不能存放元素了，空间浪费相当大，更糟的是这种情况中，数组可以使用的位置比数组长度小了很多，这意味着进一步增加了碰撞的几率，减慢了查询的效率！ 
> 所以说，当数组长度为2的n次幂的时候，不同的key算得得index相同的几率较小，那么数据在数组上分布就比较均匀，也就是说碰撞的几率小，相对的，查询的时候就不用遍历某个位置上的链表，这样查询效率也就较高了。 
    说到这里，我们再回头看一下hashmap中默认的数组大小是多少，查看源代码可以得知是16，为什么是16，而不是15，也不是20呢，看到上面annegu的解释之后我们就清楚了吧，显然是因为16是2的整数次幂的原因，在小数据量的情况下16比15和20更能减少key之间的碰撞，而加快查询的效率。
>  currentHashMap:HashTable容器在竞争激烈的并发环境下表现出效率低下的原因，是因为所有访问HashTable的线程都必须竞争同一把锁，那假如容器里有多把锁，每一把锁用于锁容器其中一部分数据，那么当多线程访问容器里不同数据段的数据时，线程间就不会存在锁竞争，从而可以有效的提高并发访问效率，这就是ConcurrentHashMap所使用的锁分段技术，首先将数据分成一段一段的存储，然后给每一段数据配一把锁，当一个线程占用锁访问其中一个段数据的时候，其他段的数据也能被其他线程访问。
### 3. 如何实现hashMap的顺序存取，可以参考LinkedHashMap的底层实现
* 归功于LinkedHashMap中的一个数据结构—Entry header了，header是一个双向链表中的首节点，该双向链表保存了entry插入的顺序，在迭代时，实际上是在迭代该双向链表。每次调用put()方法时，第一步和HashMap的put()方法一致，第二步就是将该元素的before节点指向header的before节点，after节点指向header，将header的before节点指向该元素，以完成双向链表的记录顺序。
* 构造函数和HashMap的基本一致，只是多了将accessOrder设为false的操作；而且可以将一个HashMap的对象强转为LinkedHashMap的对象。 
而且，LinkedHashMap重写了父类的钩子函数–init()，将双向链表的头结点初始化，并将其before、after节点指向了自己，其实就是对双向链表进行初始化。
* 打开LinkedHashMap的源码，Ctrl+O,输入put，你会惊奇的发现这个类里面并没有put方法，说明LinkedHashMap没有重写父类的put()方法，只是继承了父类的put()方法。那么问题来了，如果没有重写put()方法，LinkedHashMap是如何在插入数据时将数据记录到双向链表中的呢？
  答案是：LinkedHashMap重写了父类的addEntry()和createEntry()方法，并在createEntry()方法中将元素插入到双向链表的尾部。
* LikedHashMap重写了父类的get()方法,第一步调用父类的getEntry()方法，获取到相应的entry元素，第二步调用重写的recordAccess()方法，来记录访问顺序；
* LinkedHashMap作为HashMap的子类，其实现方式十分相似，区别在于，LinkedHashMap可以保证迭代顺序和插入顺序的一致，当你发现从数据库里读取的数据和返回的数据顺序不一致时 就要考虑使用LinkedHashMap了。
### 4. HashTable和ConcurrentHashMap的区别
* hashTable是单纯的对put和get方法加锁，效率底
* ConcurrentHashMap实现了一个分段锁的概念，将entry数组分成一段一段，分别对每一段加一个锁对象，效率高
* 总结当数据量小的时候，hashTable和ConcurrentHashMap效率相差不大，但是当数据量比较大的时候，hashTable使用单纯的put和get方法加锁，效率会很低，ConcurrentHashMap只对操作数据中的一部分加锁，无论数据量多大，其效率都会很高
### 5. String，StringBuffer，StringBuilder的区别
* String是字符串常量，一旦创建就不会更改
`1 String str="abc";
2 System.out.println(str);
3 str=str+"de";
4 System.out.println(str);`
代码中其实第三步的时候，原来的str被gc了，从新创建了str常量，所以String效率会很低，即对String类型的修改其实是一个对象的创建和对另一个对象回收的过程，
* 而StringBuffer和StringBuilder是变量，可以直接修改，因此效率会很高
`long start = System.currentTimeMillis();
        for (int i = 0; i < 100000; i++) {
            String str = "abc";
             str = str + "abc";
        }
        long end = System.currentTimeMillis();
        System.out.println("String:" + (end - start));

        start = System.currentTimeMillis();
        for (int i = 0; i < 100000; i++) {
            StringBuffer sb = new StringBuffer();
            sb.append("abc").append("aaa");
        }

        end = System.currentTimeMillis();
        System.out.println("StringBuffer:" + (end - start));`
  
> 可以看出StringBuffer的效率会比String的效率高一些
* 线程安全：StringBuffer是线程安全的，StringBuilder是非线程安全的
> 如果一个StringBuffer对象在字符串缓冲区被多个线程使用时，StringBuffer中很多方法可以带有synchronized关键字，所以可以保证线程是安全的，但StringBuilder的方法则没有该关键字，所以不能保证线程安全，有可能会出现一些错误的操作。所以如果要进行的操作是多线程的，那么就要使用StringBuffer，但是在单线程的情况下，还是建议使用速度比较快的StringBuilder。
* 总结一下：String：适用于少量的字符串操作的情况，StringBuilder：适用于单线程下在字符缓冲区进行大量操作的情况，StringBuffer：适用多线程下在字符缓冲区进行大量操作的情况
### 6. Object的方法有哪些，比如wait方法，为什么会有
* hashCode、getClass、equals、toString、notify、notifyAll、wait、clone、finalize、registerNatives
> Object是所有类的超类，任何一个对象都有hashcode方法，equals，任意一个对象都可以作为锁，所有有wait，notify，都可以返回运行时类型，所以有getClass
### 7. wait和sleep的区别，必须理解
* wait是属于Object类的，sleep是Thread类的。
* sleep是让执行线程进入休眠状态，发生在单个线程之间，而wait是发生在两个线程之间的，等待另一个线程释放锁对象
* sleep() 和 wait() 的区别就是 调用sleep方法的线程不会释放对象锁，而调用wait() 方法会释放对象锁
wait等待即释放锁，其它线程可以将他唤醒，而sleep，不会释放锁，其它线程必须等待其sleep完成才能获取锁
### 8. jvm的内存结构，jvm的算法
* jvm内存结构
1. 堆：所有new出来都存放在堆中，gc的主要区域，和程序员密切相关，所有线程共享java堆，当堆内存满时，无法创建对象，会抛出OutofMemoryError
1. 栈：线程私有的，随着线程的创建而创建，有一系列的栈帧组成，存放着局部变量表、操作数湛、常量池指针。当线程的调用深度大于虚拟机分配给线程栈的大小事时，会报出StackOverflowError，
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