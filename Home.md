Welcome to the java-architect-util wiki!

1. [修改EA编码格式解决EA导入源代码乱码的问题或EA同开发工具编码同步的问题](https://blog.csdn.net/tianlong1569/article/details/97139667)
1. [WITH RECURSIVE递归（4个例子）](https://blog.csdn.net/dufemt/article/details/80773394)
1. [postgre实现树状结构查询](https://blog.csdn.net/laoyao331/article/details/74060181)
1. [PostgreSQL函数如何返回数据集 [转]](https://www.cnblogs.com/ssqhan/p/7284297.html)
1. [新特性stream进行List去重](https://blog.csdn.net/bj_chengrong/article/details/111235273)
1. [2021版idea，官方获取长期免费使用资格](https://zhuanlan.zhihu.com/p/365842451)
1. [notepad++ 查找、替换、添加](https://blog.csdn.net/gdali/article/details/57075299) 示例：查找目标输入【 "\r\n        + "】，查找模式选【扩展】，效果：替换第一行引号加回车加换行，第二行两个Tab加+加空格加引号
1. [PostgreSQL ROW_NUMBER() OVER()](https://blog.csdn.net/luojinbai/article/details/45078809)
1. [PostgreSQL 数组类型](https://www.cnblogs.com/ryanzheng/p/9610182.html)
```sql
SELECT array_to_string(array_append(string_to_array('355289048853553152,355289320250187776',','),CAST (pp.ID AS TEXT)),','),
pp.ID FROM pdm_bom pp WHERE pp.ID IN (355289385106710529,356821642863448064);
```

1. [No operator matches the given name and argument type(s). You might need to add explicit type casts.](https://blog.csdn.net/qq_38516799/article/details/100935622)



### Java基础
1. [for与foreach的区别，看这里还是蛮好理解的](https://blog.csdn.net/qq_40521656/article/details/90749927)
```
1、for与foreach都可以遍历数组/集合，不过for则在较复杂的循环中效率更高。
2、foreach不可以删除/修改集合元素，而for可以
3、foreach和for都可以修改元素里面的属性
所以相比较下来for循环更为灵活。
```

1. [数组中最长连续正数或负数子序列](https://github.com/CoderDream/java-architect-util/wiki/JAVA-%E6%95%B0%E7%BB%84%E4%B8%AD%E6%9C%80%E9%95%BF%E8%BF%9E%E7%BB%AD%E6%AD%A3%E6%95%B0%E6%88%96%E8%B4%9F%E6%95%B0%E5%AD%90%E5%BA%8F%E5%88%97)




### JVM
1. [十种JVM内存溢出的情况，你碰到过几种？](https://segmentfault.com/a/1190000017226359)
1. [IDEA中VM options参数设置和说明](https://blog.csdn.net/WZH577/article/details/109624494)
1. [JVM系列之常用参数的查看和设置](https://blog.csdn.net/WZH577/article/details/109562786)

### 日志
1. [logback（四）： 输出日志到不同文件](https://blog.csdn.net/qq_2300688967/article/details/82430292)
1. [logback 中文显示乱码问题,设置utf-8格式](https://blog.csdn.net/kyfxing/article/details/96174417)

### 数据库
1. [com.mysql.jdbc.exceptions.jdbc4.MySQLNonTransientConnectionException异常解决方法](https://blog.csdn.net/q1406689423/article/details/89845338)
1. [注意mysql-connector-java的版本8.0.20，5.x的会报错]()
1. [mysql-8.0.28-winx64.zip安装配置方法图文教程(windows 64位)](https://blog.csdn.net/weixin_47153009/article/details/123070440)
1. [mysql-8.0.29-winx64.zip下载地址](https://cdn.mysql.com//Downloads/MySQL-8.0/mysql-8.0.29-winx64.zip)
1. [DBeaver 22.0 最新全系列版本激活破解，亲测可用~](https://cmsblogs.cn/3904.html)

### 多线程
1. [Java中的ThreadLocal详解](https://www.cnblogs.com/fsmly/p/11020641.html)

### 设计模式
1. [设计模式面试题](https://blog.csdn.net/weixin_43122090/article/details/105462226)

### 消息队列
1. [Kafka学习之路 （一）Kafka的简介](https://www.cnblogs.com/qingyunzong/p/9004509.html)
1. [Kafka学习之路 （二）Kafka的架构](https://www.cnblogs.com/qingyunzong/p/9004593.html)
1. [Kafka学习之路 （三）Kafka的高可用](https://www.cnblogs.com/qingyunzong/p/9004703.html)
1. [Kafka学习之路 （四）Kafka的安装](https://www.cnblogs.com/qingyunzong/p/9005062.html)
1. [Kafka学习之路 （五）Kafka在zookeeper中的存储](https://www.cnblogs.com/qingyunzong/p/9007107.html)


### ZooKeeper
1. [ZooKeeper下载安装（Windows版本）](https://blog.csdn.net/ring300/article/details/80446918)
1. [ZooKeeper启动错误：ZooKeeper audit is disabled](https://blog.csdn.net/qq_43472877/article/details/111177298)

### 缓存
1. [如何在ehcache.xml中使用本地ehcache.xsd文件](https://blog.csdn.net/weixin_37760377/article/details/82999946)
1. [ehcache springboot_SpringBoot手动使用EhCache的方法示例](https://blog.csdn.net/weixin_39946274/article/details/110653224)

### 网络协议
1. [udp如何实现可靠性传输？](https://blog.csdn.net/pangyemeng/article/details/50387078)
1. [https://www.cnblogs.com/nolaaaaa/p/8824238.html](https://www.cnblogs.com/nolaaaaa/p/8824238.html)

### 测试
1. [全栈性能测试修炼宝典：JMeter实战 完整pdf扫描版 [94MB]](https://www.jb51.net/books/581386.html)
1. [零成本实现WEB性能测试(基于APACHE JMETER) PDF 扫描版[32M]](https://www.jb51.net/books/92529.html)
1. [小菠萝测试笔记](https://www.cnblogs.com/poloyy/category/1746599.html)
1. [Jmeter接口测试之案例实战](https://www.cnblogs.com/balllyh/p/9474372.html)
1. [jmeter ---实战（详解）](https://blog.51cto.com/u_13693838/2378720)
1. [jforum3](https://github.com/CoderDream/jforum3)
1. [JForum论坛安装以及部署](https://blog.csdn.net/jhyfugug/article/details/79467369)
1. [将jmeter响应结果数据保存到本地文件](https://blog.csdn.net/qq_37405087/article/details/113650734)

#### Jmeter的HTTP请求参数
```
URL：http://localhost:8088/api/v1/link/short?longLink=http://www.baidu.com
名称：longLink
值：http://www.baidu.com/${str}-${__Random(100000,999999)}
```

### IDEA插件
1. [intellij-plugin-save-actions](https://github.com/dubreuia/intellij-plugin-save-actions/releases/tag/v2.4.0) intellij-plugin-save-actions-2.4.0.jar
1. [Idea不识别java文件（类文件显示橙色）](https://blog.csdn.net/EndTheme_Xin/article/details/84189797)
1. [IDEA 中 显示 *.properties 为中文-如果不生效就去掉勾选再勾选](https://www.cnblogs.com/zbw911/p/6194087.html)
1. [IDEA的target文件夹不见了怎么调出来(删掉target文件夹)](https://blog.csdn.net/xtho62/article/details/118643103)
1. [IDEA解决@Slf4j中log报红](https://blog.csdn.net/weixin_43707759/article/details/118215226)

### Jacoco
1. [Java代码覆盖率工具Jacoco上手指引](https://zhuanlan.zhihu.com/p/363864068)

### 数据结构与算法
1. [图论相关性质和结论整理](https://www.cnblogs.com/Ax-Dea/p/14655236.html)

### GitHub
1. [github的pull Request使用](https://www.cnblogs.com/eyunhua/p/8433193.html)


### 红杉资本相关技术
1. [高端操作！Figma + 摹客 + 插件打造实用设计平台](https://www.cnblogs.com/jongde-0077/p/14038196.html)