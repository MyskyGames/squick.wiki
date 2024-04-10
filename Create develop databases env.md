## 搭建数据库

数据库涉及四种类型的数据库，mysql、mongodb、redis、Clickhouse 这三种数据库职责也不同。搭建数据库，推荐采用docker来创建数据库实例，如果没有安装docker，请通过你分支下的包管理命令进行安装。

### 搭建Mysql玩家账号数据库

负责登录以及玩家的账号数据，本次数据库采用最新版本的mysql8。

```
docker run -d --restart always --name squick_db_mysql_1 -p 10400:33060 -e MYSQL_ROOT_PASSWORD=pwnsky_squick  mysql:8.0
```

pwnsky_squick 是密码, 导入基本sql，在 {project_path}/resource/mysql 目录下

```
docker exec -it squick_db_mysql_1 bash
mysql -uroot -ppwnsky_squick
# 复制粘贴sql代码执行即可
```


### 搭建Mongo游戏数据库

存储玩家游戏里的数据。

拉取mongo镜像并创建运行mongo容器

```
docker run -d --restart always --name squick_db_mongo_1 -p 10410:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=pwnsky_squick mongo:6.0.5 mongod --auth
```



### 搭建Redis缓存数据库

负责缓存Squick服务器之间的数据

```
docker run -d --restart always --name squick_db_redis_1 -p 10420:6379 redis:7.0 --requirepass pwnsky_squick
```



### 搭建Clickhouse日志数据库

负责记录服务器日志、游戏日志、埋点数据等。

```
docker run -d --restart always --name squick_db_clickhouse_1 -p 10430:8123 -p 10431:9000 -p 10432:9009 clickhouse/clickhouse-server:23.1.3.5-alpine
```

创建之后进入容器

```
docker exec -it squick_db_clickhouse_1 bash
vi /etc/clickhouse-server/users.xml

# 找到 <password></password>
# 在中间增加 pwnsky_squick
```



## 修改配置文件

### 修改数据库IP

采用Office软件打开{project_path}/resource/excel/DB.xlsx，修改里面的IP为你搭建的数据库ip，默认为127.0.0.1。

### 修改服务器公网IP,

打开{project_path}/resource/excel/Server.xlsx, 修改PublicIP为服务器的公网IP。

### 生成配置

修改完毕之后，需要重新生产配置文件，需执行一个脚本进行生成。linux执行如下：

```
cd {project_path}/tools
bash generate_config.sh
```

windows执行

```
cd {project_path}/tools
generate_config.bat
```





## MySQL、Redis、MongoDB 比较

|          | MySQL                                                        | Redis                                                        | MongoDB                                                      |
| :------: | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
|   类型   | RDBMS关系型数据库                                            | Nosql非关系型数据库                                          | Nosql非关系型数据库                                          |
|   特点   | 数据通常需要做结构化查询，比如join，这时候，关系型数据库就要胜出一筹 | 读写性能优异。丰富的数据类型，**包括set, zset, list, hash, string 这五种数据类型**，操作非常方便。 | 高性能、易部署、易使用、高速读写。**MongoDB 是由数据库(database)、集合(collection)、文档对象(document)三个层次组成。** |
| 使用场景 | **保存关系复杂的高价值数据。**当你的数据为结构化数据，符合关系型数据库的标准时，优先考虑使用mysql等关系型数据库，因为发展悠久，社区强大，数据量太大考虑优化、分库分表等策略； | **缓存经常被读取的热数据。**Redis是完全基于内存的，存储数据量较少，所以不单独用来作为业务数据库存储，可以配合MySQL、MongoDB等解决有实时数据获取需求的快速处理； | **保存海量低价值的数据。**数据不是特别重要，数据表结构变化较为频繁，数据量特别大，数据的并发性特别高，对事务无要求的场景。例如：日志、地理位置、json、监控数据、用户评论、爬虫数据。 |
|   优点   | 查询语句是使用传统的sql语句，拥有较为成熟的体系，成熟度很高  | 由于数据存放在内存中，因此读写性能高；                       | 提供面向文档存储，操作简单，                                 |
|   缺点   | **海量数据处理的时候效率会显著变慢**                         | **占用内存大，修改配置重启耗时**。Redis 所有数据都是放在内存中的，持久化使用 RDB 方式或者 aof 方式。 | **占用空间大**                                               |

