## 介绍
jdk1.4中加入了NIO类，引入了基于通道缓冲区的I/o操作方式，可以通过本地函数直接分配堆外内存
通过DirectByteBuffer对象引用这块内存进行操作，这样可以在一些场景中显著提高性能，因为避免了
在java堆和native堆中来回复制数据的问题
* 直接内存不受java堆内存的大小限制，受本机总内存大小的限制
* 配置虚拟机参数时，不要忽略直接内存 防止出现OutOfMemoryError异常
## 直接内存与堆内存比较：
* 直接内存申请空间币堆内存更耗费性能，当频繁申请的特别明显
* 直接内存的io读写性能要优于堆内存，在多次读写操作的情况下差异明显
## 代码
`public class ByteBufferCompare {

    public static void main(String[] args) {
        allocateCompare();
        oprateCompare();
    }

    /**
     * 直接内存和堆内存分配空间比较
     * 结论： 在数据量提升时，直接内存相比非直接内的申请，有很严重的性能问题
     */
    private static void allocateCompare() {
        int time = 10000000;//操作次数


        long st = System.currentTimeMillis();
        for (int i = 0; i < time; i++) {
            ByteBuffer buffer = ByteBuffer.allocate(2);//非直接内存分配申请
        }
        long et = System.currentTimeMillis();

        System.out.println("在进行" + time + "次分配操作时，堆内存 分配耗时:" + (et - st) + "ms");

        long st_heap = System.currentTimeMillis();
        for (int i = 0; i < time; i++) {
            //ByteBuffer.allocateDirect(int capacity) 分配新的直接字节缓冲区。
            ByteBuffer buffer = ByteBuffer.allocateDirect(2); //直接内存分配申请
        }
        long et_direct = System.currentTimeMillis();

        System.out.println("在进行" + time + "次分配操作时，直接内存 分配耗时:" + (et_direct - st_heap) + "ms");
    }

    /**
     * 直接内存 和 堆内存的 读写性能比较
     * <p>
     * 结论：直接内存在直接的IO 操作上，在频繁的读写时 会有显著的性能提升
     */
    public static void oprateCompare() {
        int time = 1000000000;

        ByteBuffer buffer = ByteBuffer.allocate(2 * time);
        long st = System.currentTimeMillis();
        for (int i = 0; i < time; i++) {

            //  putChar(char value) 用来写入 char 值的相对 put 方法
            buffer.putChar('a');
        }
        buffer.flip();
        for (int i = 0; i < time; i++) {
            buffer.getChar();
        }
        long et = System.currentTimeMillis();
        System.out.println("在进行" + time + "次读写操作时，非直接内存读写耗时：" + (et - st) + "ms");

        ByteBuffer buffer_d = ByteBuffer.allocateDirect(2 * time);
        long st_d = System.currentTimeMillis();
        for (int i = 0; i < time; i++) {
            buffer_d.putChar('a');
        }
        buffer_d.flip();

        for (int i = 0; i < time; i++) {
            buffer_d.getChar();
        }
        long et_d = System.currentTimeMillis();

        System.out.println("在进行" + time + "次读写操作时，直接内存读写耗时:" + (et_d - st_d) + "ms");
    }

}`
* 运行结果：  
在进行10000000次分配操作时，堆内存 分配耗时:113ms  
在进行10000000次分配操作时，直接内存 分配耗时:4631ms  
在进行1000000000次读写操作时，非直接内存读写耗时：877ms  
在进行1000000000次读写操作时，直接内存读写耗时:491ms
* 总结  
直接内存申请耗费性能大，但是在频繁io操作有一定优势
