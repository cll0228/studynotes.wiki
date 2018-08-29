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

   `   1 String str="abc";  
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
        System.out.println("String:" + (end - start));`  

       `start = System.currentTimeMillis();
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
### 8. jvm的内存结构，jvm的算法，垃圾收集器
***

* jvm内存结构
1. 堆：对于大多数应用来说，Java堆（Java Heap）是Java虚拟机所管理的内存中最大的一块。Java堆是被所有线程共享的一块内存区域，在虚拟机启动时创建。此内存区域的唯一目的就是存放对象实例，几乎所有的对象实例都在这里分配内存。
Java堆是垃圾收集器管理的主要区域，因此很多时候也被称做“GC堆”。如果从内存回收的角度看，由于现在收集器基本都是采用的分代收集算法，所以Java堆中还可以细分为：新生代和老年代；再细致一点的有Eden空间、From Survivor空间、To Survivor空间等。
根据Java虚拟机规范的规定，Java堆可以处于物理上不连续的内存空间中，只要逻辑上是连续的即可，就像我们的磁盘空间一样。在实现时，既可以实现成固定大小的，也可以是可扩展的，不过当前主流的虚拟机都是按照可扩展来实现的（通过-Xmx和-Xms控制）。
如果在堆中没有内存完成实例分配，并且堆也无法再扩展时，将会抛出OutOfMemoryError异常。
1. 栈：与程序计数器一样，Java虚拟机栈（Java Virtual Machine Stacks）也是线程私有的，它的生命周期与线程相同。虚拟机栈描述的是Java方法执行的内存模型：每个方法被执行的时候都会同时创建一个栈帧（Stack Frame）用于存储局部变量表、操作栈、动态链接、方法出口等信息。每一个方法被调用直至执行完成的过程，就对应着一个栈帧在虚拟机栈中从入栈到出栈的过程。 
局部变量表存放了编译期可知的各种基本数据类型（boolean、byte、char、short、int、float、long、double）、对象引用（reference类型，它不等同于对象本身，根据不同的虚拟机实现，它可能是一个指向对象起始地址的引用指针，也可能指向一个代表对象的句柄或者其他与此对象相关的位置）和returnAddress类型（指向了一条字节码指令的地址）。
其中64位长度的long和double类型的数据会占用2个局部变量空间（Slot），其余的数据类型只占用1个。局部变量表所需的内存空间在编译期间完成分配，当进入一个方法时，这个方法需要在帧中分配多大的局部变量空间是完全确定的，在方法运行期间不会改变局部变量表的大小。
在Java虚拟机规范中，对这个区域规定了两种异常状况：如果线程请求的栈深度大于虚拟机所允许的深度，将抛出StackOverflowError异常；如果虚拟机栈可以动态扩展（当前大部分的Java虚拟机都可动态扩展，只不过Java虚拟机规范中也允许固定长度的虚拟机栈），当扩展时无法申请到足够的内存时会抛出OutOfMemoryError异常。
1. 方法区：方法区（Method Area）与Java堆一样，是各个线程共享的内存区域，它用于存储已被虚拟机加载的类信息、常量、静态变量、即时编译器编译后的代码等数据。虽然Java虚拟机规范把方法区描述为堆的一个逻辑部分，但是它却有一个别名叫做Non-Heap（非堆），目的应该是与Java堆区分开来。
对于习惯在HotSpot虚拟机上开发和部署程序的开发者来说，很多人愿意把方法区称为“永久代”（Permanent Generation），本质上两者并不等价，仅仅是因为HotSpot虚拟机的设计团队选择把GC分代收集扩展至方法区，或者说使用永久代来实现方法区而已。
Java虚拟机规范对这个区域的限制非常宽松，除了和Java堆一样不需要连续的内存和可以选择固定大小或者可扩展外，还可以选择不实现垃圾收集。相对而言，垃圾收集行为在这个区域是比较少出现的，但并非数据进入了方法区就如永久代的名字一样“永久”存在了。这个区域的内存回收目标主要是针对常量池的回收和对类型的卸载，一般来说这个区域的回收“成绩”比较难以令人满意，尤其是类型的卸载，条件相当苛刻，但是这部分区域的回收确实是有必要的。
根据Java虚拟机规范的规定，当方法区无法满足内存分配需求时，将抛出OutOfMemoryError异常。 
1. 程序计数器：程序计数器（Program Counter Register）是一块较小的内存空间，它的作用可以看做是当前线程所执行的字节码的行号指示器。在虚拟机的概念模型里（仅是概念模型，各种虚拟机可能会通过一些更高效的方式去实现），字节码解释器工作时就是通过改变这个计数器的值来选取下一条需要执行的字节码指令，分支、循环、跳转、异常处理、线程恢复等基础功能都需要依赖这个计数器来完成。 
由于Java虚拟机的多线程是通过线程轮流切换并分配处理器执行时间的方式来实现的，在任何一个确定的时刻，一个处理器（对于多核处理器来说是一个内核）只会执行一条线程中的指令。因此，为了线程切换后能恢复到正确的执行位置，每条线程都需要有一个独立的程序计数器，各条线程之间的计数器互不影响，独立存储，我们称这类内存区域为“线程私有”的内存。 
      如果线程正在执行的是一个Java方法，这个计数器记录的是正在执行的虚拟机字节码指令的地址；如果正在执行的是Natvie方法，这个计数器值则为空（Undefined）。
此内存区域是唯一一个在Java虚拟机规范中没有规定任何OutOfMemoryError情况的区域。
1. 本地方法栈：本地方法栈（Native Method Stacks）与虚拟机栈所发挥的作用是非常相似的，其区别不过是虚拟机栈为虚拟机执行Java方法（也就是字节码）服务，而本地方法栈则是为虚拟机使用到的Native方法服务。虚拟机规范中对本地方法栈中的方法使用的语言、使用方式与数据结构并没有强制规定，因此具体的虚拟机可以自由实现它。甚至有的虚拟机（譬如Sun HotSpot虚拟机）直接就把本地方法栈和虚拟机栈合二为一。与虚拟机栈一样，本地方法栈区域也会抛出StackOverflowError和OutOfMemoryError异常。
***

* jvm垃圾回收算法
1. 标记清除算法，最基础的垃圾回收算法，分为两个阶段，标注和清除。标记阶段标记出所有需要回收的对象，清除阶段回收被标记的对象所占用的空间，该算法最大的问题是内存碎片化严重，后续可能发生大对象不能找到可利用空间的问题。
1. 复制算法，为了解决上述算法产生的内存碎片的问题，复制算法应运而生，按内存容量将内存划分为等大小的两块。每次只使用其中一块，当这一块内存满后将尚存活的对象复制到另一块上去，把已使用的内存清掉，这种算法虽然实现简单，内存效率高，不易产生碎片，但是最大的问题是可用内存被压缩到了原本的一半。且存活对象增多的话，Copying算法的效率会大大降低。
1. 标记整理算法，上述两种算法的结合体，标记出要清除的对象后，将存活的对象移动内存的另一端，然后清除边界端外的对象。
1. 分代收集算法（Generational Collection），当前使用最多的gc收集算法
> 分代收集法是目前大部分JVM所采用的方法，其核心思想是根据对象存活的不同生命周期将内存划分为不同的域，一般情况下将GC堆划分为老生代(Tenured/Old Generation)和新生代(Young Generation)。老生代的特点是每次垃圾回收时只有少量对象需要被回收，新生代的特点是每次垃圾回收时都有大量垃圾需要被回收，因此可以根据不同区域选择不同的算法。
> 目前大部分JVM的GC对于新生代都采取Copying算法，因为新生代中每次垃圾回收都要回收大部分对象，即要复制的操作比较少，但通常并不是按照1：1来划分新生代。一般将新生代划分为一块较大的Eden空间和两个较小的Survivor空间(From Space, To Space)，每次使用Eden空间和其中的一块Survivor空间，当进行回收时，将该两块空间中还存活的对象复制到另一块Survivor空间中。
> 而老生代因为每次只回收少量对象，因而采用Mark-Compact算法。

> 另外，不要忘记在Java基础：Java虚拟机(JVM)中提到过的处于方法区的永生代(Permanet Generation)。它用来存储class类，常量，方法描述等。对永生代的回收主要包括废弃常量和无用的类。

> 对象的内存分配主要在新生代的Eden Space和Survivor Space的From Space(Survivor目前存放对象的那一块)，少数情况会直接分配到老生代。当新生代的Eden Space和From Space空间不足时就会发生一次GC，进行GC后，Eden Space和From Space区的存活对象会被挪到To Space，然后将Eden Space和From Space进行清理。如果To Space无法足够存储某个对象，则将这个对象存储到老生代。在进行GC后，使用的便是Eden Space和To Space了，如此反复循环。当对象在Survivor区躲过一次GC后，其年龄就会+1。默认情况下年龄到达15的对象会被移到老生代中。
***

* 典型的垃圾收集器
垃圾收集算法是垃圾收集器的理论基础，而垃圾收集器就是其具体实现。下面介绍HotSpot虚拟机提供的几种垃圾收集器。
1. Serial/Serial Old
> 最古老的收集器，是一个单线程收集器，用它进行垃圾回收时，必须暂停所有用户线程。Serial是针对新生代的收集器，采用Copying算法；而Serial Old是针对老生代的收集器，采用Mark-Compact算法。优点是简单高效，缺点是需要暂停用户线程
2. ParNew
> Seral/Serial Old的多线程版本，使用多个线程进行垃圾收集。
3. Parallel Scavenge
> 新生代的并行收集器，回收期间不需要暂停其他线程，采用Copying算法。该收集器与前两个收集器不同，主要为了达到一个可控的吞吐量。
4. Parallel Old
> Parallel Scavenge的老生代版本，采用Mark-Compact算法和多线程。
5. CMS
> Current Mark Sweep收集器是一种以最小回收时间停顿为目标的并发回收器，因而采用Mark-Sw1ep算法。
6. G1
> G1(Garbage First)收集器技术的前沿成果，是面向服务端的收集器，能充分利用CPU和多核环境。是一款并行与并发收集器，它能够建立可预测的停顿时间模型。
`参考链接https://www.cnblogs.com/cielosun/p/6674431.html`
### 9. 强引用，软引用和弱引用的区别

### 10. 数组在内存中如何分配
> 比如创建一个指定大小int类型的数组，new的部分在堆内存中分配一块内存空间，给定一个默认值0（类型的默认值如下），并分配一个内存地址指定栈中的int[] arr局部变量，当给arr[0]赋值的时候，将默认值成替换成给定的值。  
`每个变量都有默认值
            byte，short, int ,long    0
        float, double,  0.0
        char  ' \u0000'   ----空字符
        boolean       false
        引用类型  null`
`参考链接https://blog.csdn.net/lcl19970203/article/details/54428358`
### 11. 用过哪些设计模式，手写一个（除单利模式外）
spring工厂模式
### 12. springmvc的核心是什么，请求的流程是怎么处理的
前端控制器dispatchservlet
 1. 用户向服务器发送请求，请求被Spring 前端控制Servelt DispatcherServlet捕获；  
 2. DispatcherServlet对请求URL进行解析，得到请求资源标识符（URI）。然后根据该URI，调用HandlerMapping获得该Handler配置的所有相关的 
    对象（包括Handler对象以及Handler对象对应的拦截器），最后以HandlerExecutionChain对象的形式返回；  
 3. DispatcherServlet 根据获得的Handler，选择一个合适的HandlerAdapter。（附注：如果成功获得HandlerAdapter后，此时将开始执行拦截器 
    的preHandler(...)方法）  
 4.  提取Request中的模型数据，填充Handler入参，开始执行Handler（Controller)。 在填充Handler的入参过程中，根据你的配置，Spring将帮 
    你做一些额外的工作：  
      HttpMessageConveter： 将请求消息（如Json、xml等数据）转换成一个对象，将对象转换为指定的响应信息  
      数据转换：对请求消息进行数据转换。如String转换成Integer、Double等  
      数据根式化：对请求消息进行数据格式化。 如将字符串转换成格式化数字或格式化日期等  
      数据验证： 验证数据的有效性（长度、格式等），验证结果存储到BindingResult或Error中  
5.  Handler执行完成后，向DispatcherServlet 返回一个ModelAndView对象；  
6.  根据返回的ModelAndView，选择一个适合的ViewResolver（必须是已经注册到Spring容器中的ViewResolver)返回给DispatcherServlet ；  
7. ViewResolver 结合Model和View，来渲染视图  
8. 将渲染结果返回给客户端。  
`参考链接https://blog.csdn.net/liangzi_lucky/article/details/52459378`
### 13. spring里面的aop的原理是什么
基于动态代理去实现的，在不改变源代码的情况的，对现有的类进行方法增加，也就是拓展了类的现有方法
### 14. mybatis如何处理结果集
### 15. java的多态表现在那里
### 16. 接口有什么作用
### 17. 说说http，https的协议
http就是简单的网络传输协议，简单，不加密，连接简单，不加密，无状态，信息明文传输  
https是在http上加入了加密操作，已安全为目标的http通道，简单的说就是http的安全版
### 18. tcp/ip协议族
### 19. osi五层网络协议
### 20. tcp，udp区别
### 21. 用过哪些加密算法：堆成加密，非堆成加密算法
### 22. 说说tcp三次握手，四次握手
### 23. cookie和seesion的区别，分布式环境怎么保存用户状态
### 24. 写一段栈溢出，堆溢出的代码
    `  //堆溢出代码 java.lang.OutOfMemoryError
    //创建对象时如果没有可以分配的堆内存，JVM就会抛出OutOfMemoryError:java heap space异常。
    private static void heap() {
        List<byte[]> list = new LinkedList<byte[]>();
        int i = 0;
        while (true) {
            list.add(new byte[5 * 1024 * 1024 * 1024]);
            System.out.println("分配次数：" + (++i));
        }
    }`

   `//栈溢出代码StackOverflowError，递归调用
    private static void stack() {
        int num = 0;
        sum(num);
    }

    static int count = 0;

    private static Integer sum(int n) {
        count++;
        System.out.println("调用次数：" + count);
        return sum(n) + 1;
    }`
### 25. ThreadLocal可以用来共享数据吗
### 26. 同步异步、阻塞、非阻塞
> 同步是一个线程调用直到等到其返回结果为止，这种状态也称为阻塞  
> 异步是一个线程调用没有立即得到响应，但是就立即返回了，没有等待这个结果响应，就去干下一件事情，这种状态也称为非阻塞
> 同步阻塞调用：得不到结果不返回，线程进入阻塞态等待。  
> 同步非阻塞调用：得不到结果不返回，线程不阻塞一直在CPU运行。  
> 异步阻塞调用：去到别的线程，让别的线程阻塞起来等待结果，自己不阻塞。  
> 异步非阻塞调用：去到别的线程，别的线程一直在运行，直到得出结果