# Hbase历史
1. Google三家马车：GSF, Map Reduce, BigTable
2. 对应Hadoop开源版本：HDFS, Hadoop, HBase

# Hbase主要特点
1. 分布式数据库，底层存储基于HDFS。
2. 基于列的存储，与mysql基于行的存储不同，易于稀疏存储、压缩。
3. 有rowkey，columnfamily的概念，每行数据有rowkey，有一到多个columnfamily，每个columnfamily中有多个column，每行数据的column可以不同。适合存储非结构化的数据。将数据按rowkey分组后，每组内的一个columnfamily下的全部列存储在一个hfile中。
4. 只有插入、删除、读取操作，没有更新操作。插入时如果rowkey已经存在，会通过version来标识记录的新旧程度，这样可保存同一个rowkey多版本的数据。version通过插入的时间戳timestamp实现，如果用户没有指定，就自动使用插入时的timestamp。
5. 易扩展，上层基于regionserver的行方向处理能力扩展，底层基于hdfs的存储扩展。
6. 支持rowkey查询，rowkey scan查询，全表查询。
7. region的概念类似关系数据库的分区分片。

# Hbase的存储方式
1. 角色：client、zookeeper、master、region server。
2. region server内的构成：多个region（包含多个store（包含1个memstore-内存、多个storefile-hdfs）），hflog。
> * region：region server负责的数据按照行分隔，分成多个region。region是hbase可用性和分布式的基本单位。
> * store：每个region负责的数据按照columnfamily分隔？分成多个store。store是hbase存储的基本单位。每个store内包括1个memstore（内存），多个storefile（hdfs）。
> * hflog：负责记录region server收到的请求日志，当系统出现写请求处理到memstore还没有落盘就挂掉的时候，可以通过hflog重新执行，保证数据操作不丢失。
3. 写hbase
> 1. client->zookeeper，zookeeper保存了含有root数据的region server地址，通过root region server拿到meta数据，查询meta数据得到client需要的region server地址，返回给client。client会缓存region server地址，用于之后的请求。
> 2. client->region server，数据写到对应的region的memstore中。
> 3. 如果memstore存储内容超过阈值，则flush到storefile。
> 4. 如果storefile个数不断增大超过阈值，则多个storefile合并成一个，触发compact，同时完成版本合并和删除。【更新和删除都是在compact这步才做的】
> 5. 如果单个storefile大小超过阈值，触发split。把1个region分为多个region。master会负责将新产生的region放到适合的region server上。
4. 读hbase
> 1. client->zookeeper，zookeeper保存了含有root数据的region server地址，通过root region server拿到meta数据，查询meta数据得到client需要的region server地址，返回给client。client会缓存region server地址，用于之后的请求。
> 2. 读region的storemem内存，如果读不到，再读storefile。

# HBase适用场景
1. 海量数据存储
2. 可以用rowkey做查询或范围查询
3. 不涉及表之间复杂关联
4. 比如：长期日志记录存储、数据库历史数据存储。

# rowkey的设计方法
1. rowkey前缀尽量随机，让region上数据的分布更均匀，比如使使用hash、md5。
2. 必出现的查询维度放在左边，方便scan查询。
3. 时间戳常放在右边，方便符合指定条件下一定时间内范围scan。

# 参考

https://blog.csdn.net/xgjianstart/article/details/53290155

https://www.cnblogs.com/csyuan/p/6543018.html
