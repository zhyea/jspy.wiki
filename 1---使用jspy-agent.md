### 简述
jspy-agent提供了方法计时以及Java对象size计算的基础。  
使用方法：在启动java应用时添加如下启动参数
```sh
-javaagent=path_to_jspy_agent_jar
```

### 配置
jspy-agent有一个配置文件jspy.properties。在这个配置文件中提供了两个配置项：
```txt
# 要监控的包名，支持正则表达式。多个包以“;”分割
monitor.packages=your.group.id.*

# 是否监控目标包所有的方法
# 如设置为false，则只为打了JSpyTimer标签的类或方法添加计时代码
monitor.all.methods=false
```
这两个配置项目前只和方法计时相关。  
其中monitor.packages指明了要添加方法计时监控的类所在的包。每个包名支持正则表达式。如有多个包以分号分隔，因此注意使用的正则表达式中不要出现分号。  
monitor.all.methods则决定了是否要对monitor.packages指定的包下的所有方法进行计时统计。设置为true，说明要对指定包下的所有方法进行计时。设置为false，则只会对含有JSpyTimer标签的类或方法进行计时统计。



