
### 应用Overview 

在jspy console首页列表选择一个应用，点击操作栏中的“**查看**”，进入该应用报表概览页：

![APP Overview](https://raw.githubusercontent.com/zhyea/jspy/master/doc/imgs/app-overview.png)

应用报表概览页上半部分动态展示了该应用近一个小时内的堆内存用量、线程信息、CPU使用率及类加载信息;  

下半部分是应用所在服务器的硬件信息、操作系统信息及网络信息:

![APP Overview](https://raw.githubusercontent.com/zhyea/jspy/master/doc/imgs/app-overview-server.png)


### 应用内存信息

点击导航栏中的“内存”字样进入应用内存报表查看页。

![APP Memory](https://raw.githubusercontent.com/zhyea/jspy/master/doc/imgs/app-mem.png)

在该页可以选择应用指定JVM区域，指定时间区间内的数据报表。

报表的上半部分是应用JVM内存实时数据报表，下半部分是应用启动后的JVM内存峰值数据报表。所以下方的内存数据报表总是呈现上升趋势（应用启动后的数据）。


### 应用GC数据


点击导航栏中的“GC”字样进入应用“GC”报表查看页。

GC报表同样分成两部分：上半部分是报表数据，下半部分是GC记录列表。

![APP GC](https://raw.githubusercontent.com/zhyea/jspy/master/doc/imgs/app-gc.png)

报表中的柱状图是GC用时，折线图是GC次数。

因为jspy-client启动时间较稍有些延迟，故此处的GC数据可能会少一些。


### 应用CPU占用率

点击导航栏中的“CPU”进入应用CPU占用率报表页。

![APP Memory](https://raw.githubusercontent.com/zhyea/jspy/master/doc/imgs/app-cpu.png)

在这里可以查看指定时间区间内的CPU占用率信息。

### 应用方法监控数据

点击导航栏中的“方法”进入应用监控方法列表页。

![APP Method List](https://raw.githubusercontent.com/zhyea/jspy/master/doc/imgs/app-method-list.png)

在列表中可以看到每个方法最近的调用次数、失败次数及最近调用时间。

点击每个方法操作栏中的“查看”字样，可以查看每个方法的统计Histogram报表。

![APP Method Detail](https://raw.githubusercontent.com/zhyea/jspy/master/doc/imgs/app-method-detail.png)

方法报表的指标稍微多一些，这里不一一介绍了。

### 应用线程数据

点击导航栏中的“线程”进入线程报表页。

![APP Threads](https://raw.githubusercontent.com/zhyea/jspy/master/doc/imgs/app-threads.png)

报表上半部分为按时间统计的线程数量报表，下半部分为最新的线程栈信息。刷新页面可以更新栈数据列表。

### 应用类信息

点击导航栏中的“类”进入应用类数据页。

![APP Classes](https://raw.githubusercontent.com/zhyea/jspy/master/doc/imgs/app-classes.png)

报表上半部分为按时间统计的应用类加载数据，下半部分为JVM编译信息、运行时信息等。

