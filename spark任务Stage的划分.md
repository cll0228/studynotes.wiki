什么是stage？   
* 用户提交的计算任务是一个由RDD构成的DAG,如果RDD在转换的时候需要做shuffle，那么这个shuffle的过程就将这个DAG分为了不同的阶段（即stage），由于shuffle的存在，不同stage是不能并行计算的，因为后面stage的计算需要前面stage的shuffle的结果，而一个stage由一组完全独立的计算任务（task）组成，每个task的运算逻辑完全相同，只不过每个task都会处理其对应的Partition，其中，partition的数量和task的数量是一致的，即一个partition会被该stage的一个task处理。
###  划分依据
* RDD在什么操作的时候需要shuffle呢？取决于在转换的时候所依赖的parent RDD(S),依赖有两种类型，一种窄依赖，一种宽依赖。
* 对于窄依赖，即当前的RDD只依赖一个父RDD，由于RDD每个Partition依赖固定数量的parent RDD的partition，因此可以通过一个task来处理这些Partition，而且这些partition相互独立，所以这些task可以并行执行
* 对于宽依赖，当前RDD依赖多个父RDD，由于需要shuffle，因此只有所有的的parentRDD 的Partition Shuffle完成，新的Partition才会形成，这样接下来的task才可以继续处理，因为宽依赖可以认为是DAG的分界线，或者说spark是根据宽依赖将job划分成不同的stage的。
### 划分过程
* stage划分是从最后一个RDD开始的，也就是触发Action的那个RDD，如图中RDD G，RDD G会从SparkContext的runJob开始，通过一下的调用栈来开始Stage的划分：
> org.apache.spark.SparkContext#runJob
> org.apache.spark.schedule.DAGScheduler#runJob
> org.apache.spark.schedule.DAGScheduler#submitJob
> org.apache.spark.schedule.DAGSchedulerEventProcessActor#receive(Jobsubmitted)
> org.apache.spark.schedule.DAGScheduler#handlerJobSubmitted

***

![a'a](https://github.com/cll0228/pic/blob/master/stage.png)
* handlerJobSubmitted会开始stage的划分。划分从RDD G的依赖开始，G依赖于两个RDD，一个是B，一个是F。对于先处理哪个，这个是随机的，假设先处理B，由于到RDD B的依赖是窄依赖，因此G和B可以划分到一个stage（即stage3）。再处理F，由于这个是宽依赖，所以这个划分成不同的stage，即stage2和stage3，其中F所在的stage是G所在的stage3的parent stage。
* 接下来处理B，由于到A是宽依赖，因为它们属于不同的stage（1和3）。这样B和G同属于stage3，而这个stage直接的parent stage有两个，就是A和F，他们分别属于stage1和stage3
* 最后，这个DAG被划分成三个stage，即A所在的stage1，C、D、E、F所在的stage2，B、G所在的stage3，其中stage1和stage2是独立的，可以并行计算，而stage3依赖于stage1和stage2，只有1和2完成计算时候，stage3才可以开始计算
* 以stage1为例，由于有三个partition，因此为生成三个org.apache.spark.scheduler.ShuffleMapTask,这些task会将结果写入到三个partition
### 
实现细节
* handlerJobSubmitted通过调用org.apache.spark.scheduler.DAGScheduler#newStage来创建finalStage，即图中的stage3

`finalStage = newStage(finalRDD,partitons.size,Node,jobId,callSite)`

newStage会获取当前的Stage的parent stage，然后创建当前的stage

`val parentStages = getParentStages(rdd,jobId)`  
`val id = newStageId,getAndIncrement()`  
`val stage = new Stage(id,rdd,numTasks,shuffleDep,ParentStages,jobId,callSite)`

通过调用getParentStages，图中stage1和stage2就会被创建出来，然后根据它们来创建stage3。  
  getParentStages是划分stage的核心实现，它负责生成当前RDD所在的stage的parent stage，实现原理是每次遇到一个shuffleDependency，即宽依赖，就会生成一个parent stage。  
  其中getShuffleMapStage就是获取ShuffleDependency所依赖的stage，如果没有就创建新的Stage  
  registerShuffleDenpendencies，负责确认该stage的parent stage是否已经生成，如果没有则生成他们，另外一个是newOrUseStage,它也是生成一个stage，不过如果这个stage已经存在，那么将恢复这个stage的结果，从而避免了重复计算。  
  
