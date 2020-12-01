## 统计指标
### 领券中心 1min内通过请求

#### 总数
grep -E '2020-08-21 11:30|2020-08-21 11:30' logs/dev-cms-client-web.log | grep "rate-limiter-statistics:act-center-list" | grep "INFO" | wc -l

#### 每分钟
grep -E '2020-08-21 11:30|2020-08-21 11:30' logs/dev-cms-client-web.log | grep "rate-limiter-statistics:act-center-list" | grep "INFO" | awk -F '|' '{print $1}' | awk -F ',' '{print $1}'|sort | uniq -c 

#### 1min内驳回请求
grep -E '2020-08-21 11:30|2020-08-21 11:30' logs/dev-cms-client-web.log | grep "rate-limiter-statistics:act-center-list" | grep "WARN" | wc -l

grep -E '2020-08-21 11:30|2020-08-21 11:30' logs/dev-cms-client-web.log | grep "rate-limiter-statistics:act-center-list" | grep "WARN" | awk -F '|' '{print $1}' | awk -F ',' '{print $1}'|sort | uniq -c 


grep -E '2020-08-25 19:57|2020-08-25 19:30' logs/cms-api-gateway.log | grep "ERROR"| awk -F '|' '{print $1$8}' | awk -F ',' '{print $1}'|sort | uniq -c 

#### 查看Nginx响应时间大于1s的请求
tailf nginx/logs/access.log | awk -F '":"' '{print $7}' | awk -F ',' '$1>2.000{print $1}'

### 首页静态文件
less logs/cms-admin-serviceAll.log | grep "finished to push home json" | awk '{print $2}'|awk -F  ':' '{print$1$2}'|sort|uniq -c|sort -nr


## 文件处理
### 上传下载
#### 上传
sz file
scp file IP:/path
#### 下载
rz
scp IP:/path file

#### 实例
#### 文件上传与下载
```
# 上传
scp -i D:\\C_Documents\\01_ProgramData\\cer\\o2o\\kp-2cqsouy0_zshangsit88.41 D:\\H_Inbox\\cms-data2.txt appsvr@99.248.1.109:~
```
```
# 下载
scp -r -i D:\\C_Documents\\01_ProgramData\\cer\\o2o\\kp-2cqsouy0_zshangsit88.41 appsvr@99.248.1.109:/home/appsvr/cao/ .
```

scp -r -i D:\\C_Documents\\01_ProgramData\\cer\\o2o\\kp-2cqsouy0_zshangsit88.41 D:\\H_Inbox\\cms-data2.txt appsvr@99.248.1.109:~

## 目录
1.统计文件夹下文件的个数
ls -l | grep "^-" | wc -l

2.统计文件夹下目录的个数
ls -l | grep "^d" | wc -l

3.统计文件夹下文件个数，包括子文件
ls -lR | grep "^-"| wc -l

4.统计文件夹下目录个数，包括子目录
ls -lR | grep "^d"| wc -l

- wc
-l
-c
-m

### df dh
df
> -h, --human-readable

- 查看磁盘空间占用情况
df -h

du
> -h, --human-readable
> -s, --summarize

- 查看文件大小
du -h test.txt

- 查看文件夹大小
du -h testdir

- 查看当前目录下所有文件磁盘空间占用情况
du -sh *

du -sh xxx  显示总目录的大小，但是不会列出目录中的每一个文件
du -sh xxx/*  列出xxx下每个目录和文件所占的容量

- 查找占用空间最大的文件与目录
du -h --max-depth=1

## 日志查询
### 时间段
- 用sed命令，格式为：sed -n '/起始时间/,/结束时间/p' 日志文件：
sed -n '/2020-05-14 07:47:38/,/2020-05-14 07:47:40/p' logs/cms-deliver-service.log
sed -n '/2020-05-14 07:[0-9][0-9]:[0-9][0-9]/,/2020-05-14 08:[0-9][0-9]:[0-9][0-9]/p' logs/cms-deliver-service.log

- 用grep，格式为：grep -E '起始时间|结束时间' 日志文件：
grep -E '2020-05-14 07:47|2020-05-14 07:48' logs/cms-deliver-service.log

## Ubuntu开机启动
Ubuntu 16.04设置rc.local开机启动命令/脚本的方法（通过update-rc.d管理Ubuntu开机启动程序/服务）

注意：rc.local脚本里面启动的用户默认为root权限。

一、rc.local脚本

rc.local脚本是一个Ubuntu开机后会自动执行的脚本，我们可以在该脚本内添加命令行指令。该脚本位于/etc/路径下，需要root权限才能修改。

该脚本具体格式如下：

#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.
  
exit 0
注意: 一定要将命令添加在exit 0之前。里面可以直接写命令或者执行Shell脚本文件sh。

二、关于放在rc.local里面时不启动的问题：

1、可以先增加日志输出功能，来查看最终为什么这个脚本不启动的原因，这个是Memcached启动时的样例文件：

#!/bin/sh -e
#
# rc.local
#
# This script is executed at the end of each multiuser runlevel.
# Make sure that the script will "exit 0" on success or any other
# value on error.
#
# In order to enable or disable this script just change the execution
# bits.
#
# By default this script does nothing.

#log
exec 2> /tmp/rc.local.log  # send stderr from rc.local to a log file  
exec 1>&2                  # send stdout to the same log file  
set -x                     # tell sh to display commands before execution 

#Memcached
/usr/local/memcache/bin/memcached -p 11211 -m 64m -d -u root

exit 0
2、rc.local文件头部/bin/sh修改为/bin/bash

3、如果是执行sh文件，那么要赋予执行权限sudo chmod +x xxx.sh，然后启动时加上sudo sh xxx.sh

三、 update-rc.d增加开机启动服务

给Ubuntu添加一个开机启动脚本，操作如下：

1、新建个脚本文件new_service.sh

#!/bin/bash
# command content
  
exit 0
2、设置权限

sudo chmod 755 new_service.sh
#或者
sudo chmod +x new_service.sh
3、把脚本放置到启动目录下

sudo mv new_service.sh /etc/init.d/
4、将脚本添加到启动脚本

执行如下指令，在这里90表明一个优先级，越高表示执行的越晚

cd /etc/init.d/
sudo update-rc.d new_service.sh defaults 90
5、移除Ubuntu开机脚本

sudo update-rc.d -f new_service.sh remove
6、通过sysv-rc-conf来管理上面启动服务的启动级别等，还是开机不启动

sudo sysv-rc-conf 
7、update-rc.d的详细参数

使用update-rc.d命令需要指定脚本名称和一些参数，它的格式看起来是这样的（需要在 root 权限下）：

update-rc.d [-n] [-f] <basename> remove
update-rc.d [-n] <basename> defaults
update-rc.d [-n] <basename> disable|enable [S|2|3|4|5]
update-rc.d <basename> start|stop <NN> <runlevels>
-n: not really
-f: force
其中：

disable|enable：代表脚本还在/etc/init.d中，并设置当前状态是手动启动还是自动启动。
start|stop：代表脚本还在/etc/init.d中，开机，并设置当前状态是开始运行还是停止运行。（启用后可配置开始运行与否）
NN：是一个决定启动顺序的两位数字值。（例如90大于80，因此80对应的脚本先启动或先停止）
runlevels：则指定了运行级别。
实例：

（1）、添加一个新的启动脚本sample_init_script，并且指定为默认启动顺序、默认运行级别（还记得前面说的吗，首先要有实际的文件存在于/etc/init.d，即若文件/etc/init.d/sample_init_script不存在，则该命令不会执行）：

update-rc.d sample_init_script defaults
上一条命令等效于（中间是一个英文句点符号）：

update-rc.d sample_init_script start 20 2 3 4 5 . stop 20 0 1 6
（2）、安装一个启动脚本sample_init_script，指定默认运行级别，但启动顺序为50：

update-rc.d sample_init_script defaults 50
（3）、安装两个启动脚本A、B，让A先于B启动，后于B停止：

update-rc.d A 10 40
update-rc.d B 20 30
（4）、删除一个启动脚本sample_init_script，如果脚本不存在则直接跳过：

update-rc.d -f sample_init_script remove
这一条命令实际上做的就是一一删除所有位于/etc/rcX.d目录下指向/etc/init.d中sample_init_script的链接（可能存在多个链接文件），update-rc.d只不过简化了这一步骤。

（5）禁止Apache/MySQL相关组件开机自启：

update-rc.d -f apache2 remove
update-rc.d -f mysql remove
8、服务的启动停止状态

#通过service，比如
sudo service xxx status
sudo service xxx start
sudo service xxx stop
sudo service xxx restart
9、查看全部服务列表

sudo service --status-all


### MySQL
1、忘记密码
通过/etc/mysql/debian.cnf中的默认用户登录MySQL
mysql -udebian-sys-maint -pFqMXki06ltDJEp0x
```
> user mysql;
> UPDATE user SET password=PASSWORD("123456") WHERE user='root';
> FLUSH PRIVILEGES;
```

## find
```
find / -name "host*" -print
```

## Ubuntu 环境变量配置
1、临时设置
export PATH=/home/yan/share/usr/local/arm/3.4.1/bin:$PATH
2、当前用户的全局设置
```
# vi ~/.bashrc 添加
export PATH=/home/yan/share/usr/local/arm/3.4.1/bin:$PATH
# 使生效 source ~/.bashrc
```
3、所有用户的全局设置
```
# sudo vi /etc/profile

# jdk
export JAVA_HOME=/opt/jdk1.8.0_211
export JRE_HOME=$JAVA_HOME/jre
export PATH=$PATH:$JAVA_HOME/bin
export CLASSPATH=./://$JAVA_HOME/lib:$JRE_HOME/lib

# zookeeper
export ZOOKEEPER_HOME=/opt/apache-zookeeper-3.6.0
export PATH=$PATH:$ZOOKEEPER_HOME/bin

# kafka
export KAFKA_HOME=/opt/kafka_2.13-2.4.1
export PATH=$PATH:$KAFKA_HOME/bin

# 使生效 source /etc/profile
```

## zookeeper 安装（单机）
- 配置环境变量
- 修改配置文件
```
cd $ZOOKEEPER_HOME/bin
cp zoo_sample.cfg zoo.cfg
```
编辑`zoo.cfg`

```
# ZooKeeper服务器心跳时间，单位为ms
tickTime=2000
# 投票选举新leader的初始化时间
initLimit=lO
# leader与follower心跳检测最大容忍时间，响应超过syncLimit*tickTime, leader认为
# follower“死掉”，从服务器列表中删除follower
syncLimit=S
# 数据目录
dataDir=/tmp/zookeeper/data
# 日志目录
dataLogDir=/tmp/zookeeper/log
# ZooKeeper对外服务端口
clientPort=2181
```
- 创建数据目录、日志目录
```
mkdir -p /tmp/zookeeper/data
mkdir -p /tmp/zookeeper/log
```
- 创建myid文件（${dataDir}/myid），写入一个数值：0，标识服务器编号
```
vi /tmp/zookeeper/data/myid
> 0

```
- 启动 `zkServer.sh start`
- 查看服务状态`zkServer.sh status`
```
ZooKeeper JMX enabled by default
Using config: /opt/apache-zookeeper-3.6.0/bin/../conf/zoo.cfg
Client port found: 2181. Client address: localhost.
Mode: standalone
```
## kafka
```
# broker的编号，如果集群中有多个broker则每个broker的编号需要设置的不同
broker.id=O
# broker对外提供的服务入口地址
listeners=PLAINTEXT://localhost:9092
# 存放消息日志文件的地址
log.dirs=/tmp/kafka-logs
# Kafka所需的ZooKeeper集群地址，为了方便演示，我们假设Kafka和ZooKeeper都安装在本机
zookeeper.connect=localhost:2181/kafka
```