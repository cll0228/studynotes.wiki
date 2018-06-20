## 查看jvm进程端口号
netstat -nltp | grep java
31481
## 垃圾回收统计 jstat -gc 31481
> [tomcat@CNSZ446511 logs]$ jstat -gc 31481
S0C    S1C    S0U    S1U      EC       EU        OC         OU       MC     MU    CCSC   CCSU   YGC     YGCT    FGC    > FGCT     GCT   
7168.0 4096.0  0.0   3939.2 656896.0 399011.6 1345024.0  1106722.5  120832.0 109741.9 14080.0 12182.4  32277  877.466  > 180   158.848 1036.313
* S0C: 年轻代中第一个survivor（幸存区）的容量
* S1C：年轻代第二个survivor（幸存区）的容量
* S0U：年轻代中第一survivor（幸存区）目前已使用空间
* S1U: 年轻代这种第二个survivor目前已经使用空间
* EC:年轻代中eden的容量
* EU:年轻代eden已经使用空间
* OC:年老代（old）的容量空间
* OU:年老代（old）目前已经使用空间
* MC:方法区容量空间
* MU:方法区已使用大小
* CCSC:压缩类空间大小
* CCSU:压缩类空间使用大小
* YGC:年轻代垃圾回收次数
* YGCT:年轻代垃圾回收消耗时间
* FGC:老年代垃圾回收次数
* FGCT:老年代垃圾回收消耗时间
* GCT:垃圾回收消耗总时间
## 类加载统计 jstat -class 31481
> Loaded  Bytes  Unloaded  Bytes     Time   
 21209 39194.9     2140  3081.4      39.30
* loaded：加载class的数量
* bytes：所占用空间大小
* unloaded：未加载数量
* bytes：未加载占用空间
* time：时间
## 编译统计 jstat -compiler 31481
Compiled Failed Invalid   Time   FailedType FailedMethod
   33153      1       0   378.27          1 com/contrastsecurity/agent/plugins/security/p onMethodEnter
* Compiled：编译数量。
* Failed：失败数量
* Invalid：不可用数量
* Time：时间
* FailedType：失败类型
* FailedMethod：失败的方法
## 堆内存统计 jstat -gccapacity 31481
> NGCMN    NGCMX     NGC     S0C   S1C       EC      OGCMN      OGCMX       OGC         OC       MCMN     MCMX      MC     CCSMN    CCSMX     CCSC    YGC    FGC 
 41984.0 672256.0 671232.0 9728.0 10240.0 650752.0    84992.0  1345024.0  1345024.0  1345024.0      0.0 1157120.0 120832.0      0.0 1048576.0  14080.0  33347   187
* NGCMN:新生代最小容量
* NGCMX:新生代最大容量
* NGC:当前新生代容量
* S0C：第一个幸存区大小
* S1C:第二个幸存区大小
* EC:eden区大小
* OGCMN：老年代最小容量
* OGCMX:老年代最大容量
* OGC:当前老年代大小，【OGC = sum(all OC），只有一个OC，OGC=OC】
* OC:年老代当前容量
* MCMN:最小元数据容量
* MCMX:最大元数据容量
* MC:当前元数据空间
* CCSMN:最小压缩类空间大小
* CCSMN：最大压缩类空间大小
* CCSC:当前压缩类空间大小
* YGC:年轻代gc次数
* FGC:老年代gc次数
## 新生代垃圾回收统计 jstat -gcnew 31481
> S0C    S1C    S0U    S1U   TT MTT  DSS      EC       EU     YGC     YGCT  
6656.0 7168.0 4850.6    0.0  1  15 7168.0 657920.0 618062.9  33752  919.443
* S0C:第一个幸存区大小
* S1C:第二个幸存区大小
* S0U:第一个幸存区的已使用大小
* S1U：第二个幸存区的使用大小
* TT:对象在新生代存活的次数
* MTT:对象在新生代存货的最大次数
* DSS:期望的幸存区大小
* EC:eden区的大小
* EU:eden已经使用大小
* YGC:年轻代垃圾回收次数统计
* YGCT:年轻代垃圾回收消耗时间统计
## 新生代内存统计 jstat -gcnewcapacity 31481
> NGCMN      NGCMX       NGC      S0CMX     S0C     S1CMX     S1C       ECMX        EC      YGC   FGC 
41984.0   672256.0   672256.0 223744.0   7168.0 223744.0   7168.0   671232.0   657920.0 33945   190
* NGCMN：新生代最小容量
* NGCMX：新生代最大容量
* NGC：当前新生代容量
* S0CMX：最大幸存1区大小
* S0C：当前幸存1区大小
* S1CMX：最大幸存2区大小
* S1C：当前幸存2区大小
* ECMX：最大伊甸园区大小
* EC：当前伊甸园区大小
* YGC：年轻代垃圾回收次数
* FGC：老年代回收次数
## 老年代垃圾回收统计 jstat -gcold 31481
> MC       MU      CCSC     CCSU       OC          OU       YGC    FGC    FGCT     GCT   
120832.0 110985.3  14080.0  12290.6   1345024.0    958156.6  34030   191  168.396 1097.104
* MC：方法区大小
* MU：方法区使用大小
* CCSC:压缩类空间大小
* CCSU:压缩类空间使用大小
* OC：老年代大小
* OU：老年代使用大小
* YGC：年轻代垃圾回收次数
* FGC：老年代垃圾回收次数
* FGCT：老年代垃圾回收消耗时间
* GCT：垃圾回收消耗总时间
## 老年代内存统计 jstat -gcoldcapacity 31481
> OGCMN       OGCMX        OGC         OC       YGC   FGC    FGCT     GCT   
    84992.0   1345024.0   1345024.0   1345024.0 34197   192  169.288 1104.144
* OGCMN：老年代最小容量
* OGCMX：老年代最大容量
* OGC：当前老年代大小
* OC：老年代大小
* YGC：年轻代垃圾回收次数
* FGC：老年代垃圾回收次数
* FGCT：老年代垃圾回收消耗时间
* GCT：垃圾回收消耗总时间
## 元数据空间统计 jstat -gcmetacapacity 31481
> MCMN       MCMX        MC       CCSMN      CCSMX       CCSC     YGC   FGC    FGCT     GCT   
       0.0  1157120.0   120832.0        0.0  1048576.0    14080.0 34317   193  170.253 1109.039
* MCMN:最小元数据容量
* MCMX：最大元数据容量
* MC：当前元数据空间大小
* CCSMN：最小压缩类空间大小
* CCSMX：最大压缩类空间大小
* CCSC：当前压缩类空间大小
* YGC：年轻代垃圾回收次数
* FGC：老年代垃圾回收次数
* FGCT：老年代垃圾回收消耗时间
* GCT：垃圾回收消耗总时间
## 总结垃圾回收统计 jstat -gcutil 31481 (各区间使用占比)
>  S0     S1     E      O      M     CCS    YGC     YGCT    FGC    FGCT     GCT   
 99.62   0.00   3.65  85.60  91.85  87.29  34346  939.677   193  170.253 1109.930
* S0：幸存1区当前使用比例
* S1：幸存2区当前使用比例
* E：伊甸园区使用比例
* O：老年代使用比例
* M：元数据区使用比例
* CCS：压缩使用比例
* YGC：年轻代垃圾回收次数
* FGC：老年代垃圾回收次数
* FGCT：老年代垃圾回收消耗时间
* GCT：垃圾回收消耗总时间
## JVM编译方法统计 jstat -printcompilation 31481
> Compiled  Size  Type Method
   33452    277    1 com/fasterxml/jackson/databind/ser/std/StdKeySerializer serialize
* Compiled：最近编译方法的数量
* Size：最近编译方法的字节码数量
* Type：最近编译方法的编译类型。
* Method：方法名标识

