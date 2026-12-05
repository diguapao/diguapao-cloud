# 基于 centos 搭建 java 开发常见的中间件与依赖服务环境

## 设置国内源

```shell
sudo mv /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo_def
curl -o /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
#或者
vi /etc/yum.repos.d/CentOS-Base.repo
#键入以下内容保存退出
# CentOS-Base.repo
#
# The mirror system uses the connecting IP address of the client and the
# update status of each mirror to pick mirrors that are updated to and
# geographically close to the client.  You should use this for CentOS updates
# unless you are manually picking other mirrors.
#
# If the mirrorlist= does not work for you, as a fall back you can try the 
# remarked out baseurl= line instead.
#
#
 
[base]
name=CentOS-$releasever - Base - mirrors.aliyun.com
failovermethod=priority
baseurl=http://mirrors.aliyun.com/centos/$releasever/os/$basearch/
        http://mirrors.aliyuncs.com/centos/$releasever/os/$basearch/
        http://mirrors.cloud.aliyuncs.com/centos/$releasever/os/$basearch/
gpgcheck=1
gpgkey=http://mirrors.aliyun.com/centos/RPM-GPG-KEY-CentOS-7
 
#released updates 
[updates]
name=CentOS-$releasever - Updates - mirrors.aliyun.com
failovermethod=priority
baseurl=http://mirrors.aliyun.com/centos/$releasever/updates/$basearch/
        http://mirrors.aliyuncs.com/centos/$releasever/updates/$basearch/
        http://mirrors.cloud.aliyuncs.com/centos/$releasever/updates/$basearch/
gpgcheck=1
gpgkey=http://mirrors.aliyun.com/centos/RPM-GPG-KEY-CentOS-7
 
#additional packages that may be useful
[extras]
name=CentOS-$releasever - Extras - mirrors.aliyun.com
failovermethod=priority
baseurl=http://mirrors.aliyun.com/centos/$releasever/extras/$basearch/
        http://mirrors.aliyuncs.com/centos/$releasever/extras/$basearch/
        http://mirrors.cloud.aliyuncs.com/centos/$releasever/extras/$basearch/
gpgcheck=1
gpgkey=http://mirrors.aliyun.com/centos/RPM-GPG-KEY-CentOS-7
 
#additional packages that extend functionality of existing packages
[centosplus]
name=CentOS-$releasever - Plus - mirrors.aliyun.com
failovermethod=priority
baseurl=http://mirrors.aliyun.com/centos/$releasever/centosplus/$basearch/
        http://mirrors.aliyuncs.com/centos/$releasever/centosplus/$basearch/
        http://mirrors.cloud.aliyuncs.com/centos/$releasever/centosplus/$basearch/
gpgcheck=1
enabled=0
gpgkey=http://mirrors.aliyun.com/centos/RPM-GPG-KEY-CentOS-7
 
#contrib - packages by Centos Users
[contrib]
name=CentOS-$releasever - Contrib - mirrors.aliyun.com
failovermethod=priority
baseurl=http://mirrors.aliyun.com/centos/$releasever/contrib/$basearch/
        http://mirrors.aliyuncs.com/centos/$releasever/contrib/$basearch/
        http://mirrors.cloud.aliyuncs.com/centos/$releasever/contrib/$basearch/
gpgcheck=1
enabled=0
gpgkey=http://mirrors.aliyun.com/centos/RPM-GPG-KEY-CentOS-7

#更新源
sudo yum clean all
sudo yum makecache
sudo yum update
```

## 部署 MariaDB 11.4

使用 MariaDB 11.4 代替 MySQL Server

官方文档地址：[下载 MariaDB 服务器 - MariaDB.org](https://mariadb.org/download/?t=repo-config&d=CentOS+7&v=11.4&r_m=serverion)

```shell
#安装EPEL仓库
sudo yum install epel-release

# 安装pv工具
sudo yum install pv

# 要在centos系统中导入MariaDB仓库密钥，需要执行以下命令
vi /etc/yum.repos.d/MariaDB.repo
#键入已下内容保存退出
# MariaDB 11.4 CentOS repository list - created 2024-10-29 02:59 UTC
# https://mariadb.org/download/
[mariadb]
name = MariaDB
# rpm.mariadb.org is a dynamic mirror if your preferred mirror goes offline. See https://mariadb.org/mirrorbits/ for details.
# baseurl = https://rpm.mariadb.org/11.4/centos/$releasever/$basearch
baseurl = https://mirror.serverion.com/mariadb/yum/11.4/centos/$releasever/$basearch
module_hotfixes = 1
# gpgkey = https://rpm.mariadb.org/RPM-GPG-KEY-MariaDB
gpgkey = https://mirror.serverion.com/mariadb/yum/RPM-GPG-KEY-MariaDB
gpgcheck = 1

#安装
sudo yum install MariaDB-server MariaDB-client
#验证
mariadb -V

sudo systemctl enable mariadb && sudo systemctl start mariadb && sudo systemctl status mariadb
# sudo systemctl stop mariadb
# sudo systemctl restart mariadb

# 检查服务日志
sudo journalctl -u mariadb

# 设置远程访问
vi /etc/my.cnf.d/server.cnf
# bind-address = 127.0.0.1 修改为 bind-address = 0.0.0.0

# 开启root远程连接
sudo mysql -u root -p
# 不知道密码，直接回车，然后执行以下命令
USE mysql;
ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
FLUSH PRIVILEGES;
EXIT;
#使用新密码登陆
mysql -u root -proot
#授予root用户远程(任意IP)登录权限
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '新密码' WITH GRANT OPTION;
FLUSH PRIVILEGES;

#重启mariadb
sudo systemctl restart mariadb

#防火墙放行
sudo firewall-cmd --permanent --add-port=3306/tcp
sudo firewall-cmd --reload
#关闭iptables
sudo systemctl stop firewalld && sudo systemctl disable firewalld

#确保您的防火墙允许TCP端口3306上的流量
sudo ss -tulnp | grep 3306
#多个端口进程查看
ss -tuln | grep -E ':(9876|10909|10911|10912|18080|18180|18081|9997|9998)\b'

# 验证远程连接
mysql -uroot -proot -h 192.168.11.66 -P 3306

#阻止 mariadb 自动升级
vi /etc/yum.conf
#追加
exclude=mariadb* MariaDB*

#！！！！！ 卸载
#sudo systemctl stop mariadb
#sudo yum remove mariadb-server mariadb-client mariadb-common # 卸载MariaDB软件包
#sudo yum remove $(rpm -qa | grep mariadb)
#sudo rm -rf /var/lib/mysql #删除MariaDB数据和配置文件
#sudo rm -rf /var/log/mariadb
#sudo rm -rf /etc/mysql /etc/systemd/system/mariadb.service.d
#sudo rm -f /usr/lib/systemd/system/mariadb.service
#sudo groupdel mysql
#sudo userdel mysql
#sudo sed -i '/^export JAVA_HOME/d' ~/.bashrc
#sudo sed -i '/^export PATH/d' ~/.bashrc
#sudo source ~/.bashrc
#sudo yum clean all
#find / -name "mariadb" 2>/dev/null
#sudo systemctl daemon-reload
```

## 部署 MongoDB Community Edition 6.0

官方文档：[在 Red Hat 或 CentOS 上安装 MongoDB Community Edition - MongoDB 手册 v6.0](https://www.mongodb.com/zh-cn/docs/v6.0/tutorial/install-mongodb-on-red-hat/)

```shell
vi /etc/yum.repos.d/mongodb-org-6.0.repo
#键入以下内容后保存
[mongodb-org-6.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/7/mongodb-org/6.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://pgp.mongodb.com/server-6.0.asc

#安装
#sudo yum install -y mongodb-org
#安装特定版本
sudo yum install -y mongodb-org-6.0.17 mongodb-org-database-6.0.17 mongodb-org-server-6.0.17 mongodb-org-mongos-6.0.17 mongodb-org-tools-6.0.17

#阻止mongodb自动升级
vi /etc/yum.conf
#追加
exclude=mongodb-org,mongodb-org-database,mongodb-org-server,mongodb-mongosh,mongodb-org-mongos,mongodb-org-tools

#启动
sudo systemctl enable mongod && sudo systemctl daemon-reload && sudo systemctl start mongod && sudo systemctl status mongod

# 设置可远程访问、帐户和密码
# 进入命令行
mongosh
# 选择数据库admin
use admin
# 创建账户
db.createUser({ user: "admin", pwd: "admin", roles: [ { role: "root", db: "admin" } ] })

# 修改配置
vi /etc/mongod.conf
# 修改 bindIp: 127.0.0.1 为 bindIp: 0.0.0.0
# 并添加一下内容
security:
  authorization: enabled

#重启mongod
systemctl restart mongod && sudo systemctl status mongod

#查看正在运行的 mongodb 进程
ps -ef | grep mongod

#防火墙放行
sudo firewall-cmd --permanent --add-port=27017/tcp
sudo firewall-cmd --reload
```

### 相关目录

日志：/var/log/mongodb/mongod.log

配置文件 /etc/mongod.conf

数据目录 /var/lib/mongo

日志目录 /var/log/mongodb

## 部署 Redis 7.0.2

```shell

# 首先安装依赖gcc, 后面需要使用make编译redis
yum install gcc -y

# 创建进入 /usr/local/redis 目录, 把源码下载到这里
sudo mkdir -p /usr/local/redis && cd /usr/local/redis

# 下载 redis 7.0.2 的源码,github被墙,可以使用国内的地址
curl -o redis-7.0.2.tar.gz  http://download.redis.io/releases/redis-7.0.2.tar.gz

# 解压缩
tar zxvf redis-7.0.2.tar.gz

# 进入解压后的文件夹
cd redis-7.0.2

# 编译并安装 redis, 漫长的等待...
make && make install

# 安装完成后，redis会被默认安装在 /usr/local/bin/
# 查看下这个目录下的文件,可以看到有 redis-server, 这个文件就是redis的服务程序了
ls /usr/local/bin/

# 启动 Redis
# 因为redis被默认安装在/usr/local/bin,这个目录默认就在系统的环境变量中(不信，你可以使用 env 命令,查看一下你的 PATH 是不是有)
# 所以,我们可以在任意位置运行 redis-server 来启动 redis
redis-server #注意这是前台启动

#修改配置
cp /usr/local/redis/redis-7.0.2/redis.conf /usr/local/redis/redis-7.0.2/redis.conf_bak
vi /usr/local/redis/redis-7.0.2/redis.conf
# 后台启动：daemonize yes
# 设置密码：requirepass 你的密码
# 设置端口：port 6379
# 远程访问：bind 0.0.0.0

#开机自启
sudo tee /etc/systemd/system/redis.service <<EOF
[Unit]
Description=redis-server
After=network.target

[Service]
Type=forking

ExecStart=/usr/local/bin/redis-server /usr/local/redis/redis-7.0.2/redis.conf
PrivateTmp=true

[Install]
WantedBy=multi-user.target

EOF

#重新加载系统服务并设置redis开机自启
systemctl daemon-reload && systemctl enable redis

#启动，停止，卸载，查看状态
# 启动redis服务
systemctl start redis

# 查看服务状态
systemctl status redis

# 停止服务
systemctl stop redis

# 取消开机自动启动(卸载服务)
systemctl disabled redis

#查看正在运行的redis进程
ps -ef | grep redis

#防火墙放行
sudo firewall-cmd --permanent --add-port=6379/tcp
sudo firewall-cmd --reload
```

### 创建集群

#### node1

```shell
# 配置原本部署好的一个 redis 节点，作为 node1
# node1
# 编辑配置文件，入以下配置（！！！原有配置需先备份）
cp /usr/local/redis/redis-7.0.2/redis.conf /usr/local/redis/redis-7.0.2/redis.conf_back_20250327
sudo tee /usr/local/redis/redis-7.0.2/redis.conf <<EOF
# 每个节点的端口号不同，分别设置为 6379、6380、6381
port 6379
# 绑定到本地地址（如果需要远程访问，可以改为 0.0.0.0）
bind 0.0.0.0
# 认证密码
requirepass redis
# 设置主从复制时的密码
masterauth redis
# 启用集群模式
cluster-enabled yes
# 集群配置文件路径
cluster-config-file /usr/local/redis/redis-7.0.2/node.conf
# 节点超时时间（毫秒）
cluster-node-timeout 15000

# 开启 AOF 持久化（可选），默认每秒执行一次 fsync
appendonly yes
 # AOF 文件名
appendfilename "appendonly.aof"
# 每秒同步一次到磁盘
appendfsync everysec

# 启用 RDB 持久化
# 如果 900 秒内有至少 1 个键被修改，则触发保存
save 900 1
# 如果 300 秒内有至少 10 个键被修改，则触发保存
save 300 10
# 如果 60 秒内有至少 10000 个键被修改，则触发保存
save 60 10000

 # 后台运行
daemonize yes
# PID 文件路径，根据端口号调整
pidfile /usr/local/redis/redis-7.0.2/redis.pid
# 日志文件路径
logfile "redis.log"
# 数据存储目录
dir /usr/local/redis/redis-7.0.2/data
EOF

# 启动 node1 并查看状态
systemctl start redis && systemctl status redis
```

#### node2

```shell

# 创建 node2 配置目录
mkdir -p /usr/local/redis/redis-7.0.2-node2
# 编辑配置文件，入以下配置
sudo tee /usr/local/redis/redis-7.0.2-node2/redis.conf <<EOF
# 每个节点的端口号不同，分别设置为 6379、6380、6381
port 6380
# 绑定到本地地址（如果需要远程访问，可以改为 0.0.0.0）
bind 0.0.0.0
# 认证密码
requirepass redis
# 设置主从复制时的密码
masterauth redis
# 启用集群模式
cluster-enabled yes
# 集群配置文件路径
cluster-config-file /usr/local/redis/redis-7.0.2-node2/node.conf
# 节点超时时间（毫秒）
cluster-node-timeout 15000

# 开启 AOF 持久化（可选），默认每秒执行一次 fsync
appendonly yes
 # AOF 文件名
appendfilename "appendonly.aof"
# 每秒同步一次到磁盘
appendfsync everysec

# 启用 RDB 持久化
# 如果 900 秒内有至少 1 个键被修改，则触发保存
save 900 1
# 如果 300 秒内有至少 10 个键被修改，则触发保存
save 300 10
# 如果 60 秒内有至少 10000 个键被修改，则触发保存
save 60 10000

 # 后台运行
daemonize yes
# PID 文件路径，根据端口号调整
pidfile /usr/local/redis/redis-7.0.2-node2/redis.pid
# 日志文件路径
logfile "redis.log"
# 数据存储目录
dir /usr/local/redis/redis-7.0.2-node2/data
EOF



# node2 开机自启
sudo tee /etc/systemd/system/redis6380.service <<EOF
[Unit]
Description=redis6380-server
After=network.target

[Service]
Type=forking

ExecStart=/usr/local/bin/redis-server /usr/local/redis/redis-7.0.2-node2/redis.conf
PrivateTmp=true

[Install]
WantedBy=multi-user.target

EOF
# 重新加载系统服务并设置redis开机自启
systemctl daemon-reload && systemctl enable redis6380
# 启动 node2 并查看状态
systemctl start redis6380 && systemctl status redis6380
```

#### node3

```shell

# 创建 node3 配置目录
mkdir -p /usr/local/redis/redis-7.0.2-node3
# 编辑配置文件，写入以下配置
sudo tee /usr/local/redis/redis-7.0.2-node3/redis.conf <<EOF
# 每个节点的端口号不同，分别设置为 6379、6380、6381
port 6381
# 绑定到本地地址（如果需要远程访问，可以改为 0.0.0.0）
bind 0.0.0.0
# 认证密码
requirepass redis
# 设置主从复制时的密码
masterauth redis
# 启用集群模式
cluster-enabled yes
# 集群配置文件路径
cluster-config-file /usr/local/redis/redis-7.0.2-node3/node.conf
# 节点超时时间（毫秒）
cluster-node-timeout 15000

# 开启 AOF 持久化（可选），默认每秒执行一次 fsync
appendonly yes
 # AOF 文件名
appendfilename "appendonly.aof"
# 每秒同步一次到磁盘
appendfsync everysec

# 启用 RDB 持久化
# 如果 900 秒内有至少 1 个键被修改，则触发保存
save 900 1
# 如果 300 秒内有至少 10 个键被修改，则触发保存
save 300 10
# 如果 60 秒内有至少 10000 个键被修改，则触发保存
save 60 10000

 # 后台运行
daemonize yes
# PID 文件路径，根据端口号调整
pidfile /usr/local/redis/redis-7.0.2-node3/redis.pid
# 日志文件路径
logfile "redis.log"
# 数据存储目录
dir /usr/local/redis/redis-7.0.2-node3/data
EOF


# node3 开机自启
sudo tee /etc/systemd/system/redis6381.service <<EOF
[Unit]
Description=redis6381-server
After=network.target

[Service]
Type=forking

ExecStart=/usr/local/bin/redis-server /usr/local/redis/redis-7.0.2-node3/redis.conf
PrivateTmp=true

[Install]
WantedBy=multi-user.target

EOF
# 重新加载系统服务并设置redis开机自启
systemctl daemon-reload && systemctl enable redis6381
# 启动 node3 并查看状态
systemctl start redis6381 && systemctl status redis6381
```

#### node4

```shell

# 创建 node4 配置目录
mkdir -p /usr/local/redis/redis-7.0.2-node4/data
# 编辑配置文件，写入以下配置
sudo tee /usr/local/redis/redis-7.0.2-node4/redis.conf <<EOF
# 每个节点的端口号不同，分别设置为 6379、6380、6381、6382、6383、6384
port 6382
# 绑定到本地地址（如果需要远程访问，可以改为 0.0.0.0）
bind 0.0.0.0
# 认证密码
requirepass redis
# 设置主从复制时的密码
masterauth redis
# 启用集群模式
cluster-enabled yes
# 集群配置文件路径
cluster-config-file /usr/local/redis/redis-7.0.2-node4/node.conf
# 节点超时时间（毫秒）
cluster-node-timeout 15000

# 开启 AOF 持久化（可选），默认每秒执行一次 fsync
appendonly yes
 # AOF 文件名
appendfilename "appendonly.aof"
# 每秒同步一次到磁盘
appendfsync everysec

# 启用 RDB 持久化
# 如果 900 秒内有至少 1 个键被修改，则触发保存
save 900 1
# 如果 300 秒内有至少 10 个键被修改，则触发保存
save 300 10
# 如果 60 秒内有至少 10000 个键被修改，则触发保存
save 60 10000

 # 后台运行
daemonize yes
# PID 文件路径，根据端口号调整
pidfile /usr/local/redis/redis-7.0.2-node4/redis.pid
# 日志文件路径
logfile "redis.log"
# 数据存储目录
dir /usr/local/redis/redis-7.0.2-node4/data
EOF

# node4 开机自启
sudo tee /etc/systemd/system/redis6382.service <<EOF
[Unit]
Description=redis6382-server
After=network.target

[Service]
Type=forking

ExecStart=/usr/local/bin/redis-server /usr/local/redis/redis-7.0.2-node4/redis.conf
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF
# 重新加载系统服务并设置redis开机自启
systemctl daemon-reload && systemctl enable redis6382
# 启动 node4 并查看状态
systemctl start redis6382 && systemctl status redis6382
```

#### node5

```shell

# 创建 node5 配置目录
mkdir -p /usr/local/redis/redis-7.0.2-node5/data
# 编辑配置文件，写入以下配置
sudo tee /usr/local/redis/redis-7.0.2-node5/redis.conf <<EOF
# 每个节点的端口号不同，分别设置为 6379、6380、6381、6382、6383、6384
port 6383
# 绑定到本地地址（如果需要远程访问，可以改为 0.0.0.0）
bind 0.0.0.0
# 认证密码
requirepass redis
# 设置主从复制时的密码
masterauth redis
# 启用集群模式
cluster-enabled yes
# 集群配置文件路径
cluster-config-file /usr/local/redis/redis-7.0.2-node5/node.conf
# 节点超时时间（毫秒）
cluster-node-timeout 15000

# 开启 AOF 持久化（可选），默认每秒执行一次 fsync
appendonly yes
 # AOF 文件名
appendfilename "appendonly.aof"
# 每秒同步一次到磁盘
appendfsync everysec

# 启用 RDB 持久化
# 如果 900 秒内有至少 1 个键被修改，则触发保存
save 900 1
# 如果 300 秒内有至少 10 个键被修改，则触发保存
save 300 10
# 如果 60 秒内有至少 10000 个键被修改，则触发保存
save 60 10000

 # 后台运行
daemonize yes
# PID 文件路径，根据端口号调整
pidfile /usr/local/redis/redis-7.0.2-node5/redis.pid
# 日志文件路径
logfile "redis.log"
# 数据存储目录
dir /usr/local/redis/redis-7.0.2-node5/data
EOF

# node5 开机自启
sudo tee /etc/systemd/system/redis6383.service <<EOF
[Unit]
Description=redis6383-server
After=network.target

[Service]
Type=forking

ExecStart=/usr/local/bin/redis-server /usr/local/redis/redis-7.0.2-node5/redis.conf
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF
# 重新加载系统服务并设置redis开机自启
systemctl daemon-reload && systemctl enable redis6383
# 启动 node5 并查看状态
systemctl start redis6383 && systemctl status redis6383
```

#### node6

```shell

# 创建 node6 配置目录
mkdir -p /usr/local/redis/redis-7.0.2-node6/data
# 编辑配置文件，写入以下配置
sudo tee /usr/local/redis/redis-7.0.2-node6/redis.conf <<EOF
# 每个节点的端口号不同，分别设置为 6379、6380、6381、6382、6383、6384
port 6384
# 绑定到本地地址（如果需要远程访问，可以改为 0.0.0.0）
bind 0.0.0.0
# 认证密码
requirepass redis
# 设置主从复制时的密码
masterauth redis
# 启用集群模式
cluster-enabled yes
# 集群配置文件路径
cluster-config-file /usr/local/redis/redis-7.0.2-node6/node.conf
# 节点超时时间（毫秒）
cluster-node-timeout 15000

# 开启 AOF 持久化（可选），默认每秒执行一次 fsync
appendonly yes
 # AOF 文件名
appendfilename "appendonly.aof"
# 每秒同步一次到磁盘
appendfsync everysec

# 启用 RDB 持久化
# 如果 900 秒内有至少 1 个键被修改，则触发保存
save 900 1
# 如果 300 秒内有至少 10 个键被修改，则触发保存
save 300 10
# 如果 60 秒内有至少 10000 个键被修改，则触发保存
save 60 10000

 # 后台运行
daemonize yes
# PID 文件路径，根据端口号调整
pidfile /usr/local/redis/redis-7.0.2-node6/redis.pid
# 日志文件路径
logfile "redis.log"
# 数据存储目录
dir /usr/local/redis/redis-7.0.2-node6/data
EOF

# node6 开机自启
sudo tee /etc/systemd/system/redis6384.service <<EOF
[Unit]
Description=redis6384-server
After=network.target

[Service]
Type=forking

ExecStart=/usr/local/bin/redis-server /usr/local/redis/redis-7.0.2-node6/redis.conf
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF
# 重新加载系统服务并设置redis开机自启
systemctl daemon-reload && systemctl enable redis6384
# 启动 node6 并查看状态
systemctl start redis6384 && systemctl status redis6384
```

#### 创建 Redis 集群

```shell
# 执行以下命令，创建集群集群。-a 参数用于指定认证密码。--cluster-replicas 1 表示每个节点一个副本。
redis-cli --cluster create 192.168.11.66:6379 192.168.11.66:6380 192.168.11.66:6381 192.168.11.66:6382 192.168.11.66:6383 192.168.11.66:6384 --cluster-replicas 1 -a redis
```

##### 添加从节点

```shell
# 主节点获取 节点id 如下：
redis-cli -h 192.168.11.66 -p 6379
192.168.11.66:6379> AUTH redis
OK
192.168.11.66:6379> CLUSTER NODES
e4a81f20411d9a8978597b933156e21a3f5645c8 192.168.11.66:6379@16379 myself,master - 0 1743582270162 0 connected
# cluster-master-id 为 e4a81f20411d9a8978597b933156e21a3f5645c8

# 将 192.168.11.66:6380 这个节点添加为 192.168.11.66:6379 的从节点
redis-cli --cluster add-node 192.168.11.66:6380 192.168.11.66:6379 --cluster-slave --cluster-master-id e4a81f20411d9a8978597b933156e21a3f5645c8 -a redis

# 同理，将 192.168.11.66:6381 这个节点添加为 192.168.11.66:6379 的从节点
redis-cli --cluster add-node 192.168.11.66:6381 192.168.11.66:6379 --cluster-slave --cluster-master-id e4a81f20411d9a8978597b933156e21a3f5645c8 -a redis

# 检查哈希槽分配情况
redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER SLOTS
# 查找未分配的哈希槽
redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER INFO
redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER NODES
```

### 测试集群

#### 基本读写

```shell
redis-cli -c -h 192.168.11.66 -p 6379 -a redis SET diguapao "12345678987654321-"
redis-cli -c -h 192.168.11.66 -p 6381 -a redis GET diguapao
```

#### 跨节点的数据存储

```shell
# 根据槽位早数据所在节点
redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER KEYSLOT diguapao
# 在不通节点访问数据
redis-cli -c -h 192.168.11.66 -p 6381 -a redis GET diguapao
```

#### 高可用性（故障转移）

```shell
#查看主从关系
redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER NODES
#停止主节点，看从节点是否接管
redis-cli -c -h 192.168.11.66 -p 6379 -a redis SHUTDOWN
redis-cli -c -h 192.168.11.66 -p 6384 -a redis CLUSTER NODES
#启动复原来的主节点 6379，6384 变为主节点，6379变为从节点
systemctl start redis && systemctl status redis
redis-cli -c -h 192.168.11.66 -p 6384 -a redis CLUSTER NODES
```

#### 负载均衡

python 脚本写入数据，python 版本：python2

```shell
# 验证python环境
[root@javaevn test]# python --version
Python 2.7.5

sudo yum update
sudo yum install python-pip

pip install redis==2.10.6

mkdir -p /usr/local/redis/test
sudo tee /usr/local/redis/test/load_balanc.py <<EOF
# -*- coding: utf-8 -*-
"""
测试 Redis Cluster 的负载均衡

Windows 下 python3 安装依赖
py -m pip install redis
py -m pip install redis-py-cluster
"""

from rediscluster import RedisCluster
import random

# 定义 Redis 集群的启动节点
startup_nodes = [
    {"host": "192.168.11.66", "port": "6379"},
    {"host": "192.168.11.66", "port": "6380"},
    {"host": "192.168.11.66", "port": "6381"},
]

# 连接到 Redis 集群
client = RedisCluster(
    startup_nodes=startup_nodes,
    decode_responses=True,
    password="redis",  # 如果没有密码，请删除此参数
)

# 写入 10000 条数据
for i in range(10000):
    key = f"key{i}"  # 键
    value = f"value{random.randint(1, 1000)}"  # 值
    client.set(key, value)  # 写入数据

print("数据写入完成！")
EOF
python /usr/local/redis/test/load_balanc.py
```

```shell
# 检查数据分布
redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER COUNTKEYSINSLOT 0
redis-cli -c -h 192.168.11.66 -p 6380 -a redis CLUSTER COUNTKEYSINSLOT 5461
redis-cli -c -h 192.168.11.66 -p 6380 -a redis CLUSTER COUNTKEYSINSLOT 10922
redis-cli -c -h 192.168.11.66 -p 6381 -a redis CLUSTER COUNTKEYSINSLOT 16383
# 清空测试数据（需要连接到主节点）
redis-cli -h 192.168.11.66 -p 6384 -a redis FLUSHALL
```

### 删除集群

```shell
redis-cli -h 192.168.11.66 -p 6379 -a redis SHUTDOWN
redis-cli -h 192.168.11.66 -p 6380 -a redis SHUTDOWN
redis-cli -h 192.168.11.66 -p 6381 -a redis SHUTDOWN
redis-cli -h 192.168.11.66 -p 6382 -a redis SHUTDOWN
redis-cli -h 192.168.11.66 -p 6383 -a redis SHUTDOWN
redis-cli -h 192.168.11.66 -p 6384 -a redis SHUTDOWN

systemctl status redis
systemctl status redis6380
systemctl status redis6381
systemctl status redis6382
systemctl status redis6383
systemctl status redis6384

ps aux | grep redis

rm -rf /usr/local/redis/redis-7.0.2/data/dump.rdb
rm -rf /usr/local/redis/redis-7.0.2/data/appendonlydir
rm -rf /usr/local/redis/redis-7.0.2-node2/data/dump.rdb
rm -rf /usr/local/redis/redis-7.0.2-node2/data/appendonlydir
rm -rf /usr/local/redis/redis-7.0.2-node3/data/dump.rdb
rm -rf /usr/local/redis/redis-7.0.2-node3/data/appendonlydir
rm -rf /usr/local/redis/redis-7.0.2-node4/data/dump.rdb
rm -rf /usr/local/redis/redis-7.0.2-node4/data/appendonlydir
rm -rf /usr/local/redis/redis-7.0.2-node5/data/dump.rdb
rm -rf /usr/local/redis/redis-7.0.2-node5/data/appendonlydir
rm -rf /usr/local/redis/redis-7.0.2-node6/data/dump.rdb
rm -rf /usr/local/redis/redis-7.0.2-node6/data/appendonlydir

rm -rf /usr/local/redis/redis-7.0.2/node.conf
rm -rf /usr/local/redis/redis-7.0.2-node2/node.conf
rm -rf /usr/local/redis/redis-7.0.2-node3/node.conf
rm -rf /usr/local/redis/redis-7.0.2-node4/node.conf
rm -rf /usr/local/redis/redis-7.0.2-node5/node.conf
rm -rf /usr/local/redis/redis-7.0.2-node6/node.conf


```

### 重置集群

如果想重置集群，那么需在删除集群后进行操作。

在执行删除集群后，启动各个节点。

```shell
systemctl start redis     && systemctl status redis
systemctl start redis6380 && systemctl status redis6380
systemctl start redis6381 && systemctl status redis6381
systemctl start redis6382 && systemctl status redis6382
systemctl start redis6383 && systemctl status redis6383
systemctl start redis6384 && systemctl status redis6384
```

重新创建集群

```shell
redis-cli --cluster create 192.168.11.66:6379 192.168.11.66:6380 192.168.11.66:6381 192.168.11.66:6382 192.168.11.66:6383 192.168.11.66:6384 --cluster-replicas 1 -a redis
```

控制台输出

```shell
[root@javaevn ~]# redis-cli --cluster create 192.168.11.66:6379 192.168.11.66:6380 192.168.11.66:6381 192.168.11.66:6382 192.168.11.66:6383 192.168.11.66:6384 --cluster-replicas 1 -a redis
Warning: Using a password with '-a' or '-u' option on the command line interface may not be safe.
>>> Performing hash slots allocation on 6 nodes...
Master[0] -> Slots 0 - 5460
Master[1] -> Slots 5461 - 10922
Master[2] -> Slots 10923 - 16383
Adding replica 192.168.11.66:6383 to 192.168.11.66:6379
Adding replica 192.168.11.66:6384 to 192.168.11.66:6380
Adding replica 192.168.11.66:6382 to 192.168.11.66:6381
>>> Trying to optimize slaves allocation for anti-affinity
[WARNING] Some slaves are in the same host as their master
M: e8d317994907ddaa5b6289e60f9561731d9a7b24 192.168.11.66:6379
   slots:[0-5460] (5461 slots) master
M: afcc41d62f7b256b25cde1099238cebc352b28ba 192.168.11.66:6380
   slots:[5461-10922] (5462 slots) master
M: 54a6692c1a8a5caa25a01e680090253add065977 192.168.11.66:6381
   slots:[10923-16383] (5461 slots) master
S: 5233816bf9dd5d54f2ff3fd51ec5a23dbe33f38c 192.168.11.66:6382
   replicates afcc41d62f7b256b25cde1099238cebc352b28ba
S: c5f956ba72c322eb47e743ca1196316b8112c6b5 192.168.11.66:6383
   replicates 54a6692c1a8a5caa25a01e680090253add065977
S: d846b253cf715bc5c60d9de715509db3e62c75b7 192.168.11.66:6384
   replicates e8d317994907ddaa5b6289e60f9561731d9a7b24
Can I set the above configuration? (type 'yes' to accept): yes
>>> Nodes configuration updated
>>> Assign a different config epoch to each node
>>> Sending CLUSTER MEET messages to join the cluster
Waiting for the cluster to join
..
>>> Performing Cluster Check (using node 192.168.11.66:6379)
M: e8d317994907ddaa5b6289e60f9561731d9a7b24 192.168.11.66:6379
   slots:[0-5460] (5461 slots) master
   1 additional replica(s)
S: d846b253cf715bc5c60d9de715509db3e62c75b7 192.168.11.66:6384
   slots: (0 slots) slave
   replicates e8d317994907ddaa5b6289e60f9561731d9a7b24
M: afcc41d62f7b256b25cde1099238cebc352b28ba 192.168.11.66:6380
   slots:[5461-10922] (5462 slots) master
   1 additional replica(s)
S: c5f956ba72c322eb47e743ca1196316b8112c6b5 192.168.11.66:6383
   slots: (0 slots) slave
   replicates 54a6692c1a8a5caa25a01e680090253add065977
S: 5233816bf9dd5d54f2ff3fd51ec5a23dbe33f38c 192.168.11.66:6382
   slots: (0 slots) slave
   replicates afcc41d62f7b256b25cde1099238cebc352b28ba
M: 54a6692c1a8a5caa25a01e680090253add065977 192.168.11.66:6381
   slots:[10923-16383] (5461 slots) master
   1 additional replica(s)
[OK] All nodes agree about slots configuration.
>>> Check for open slots...
>>> Check slots coverage...
[OK] All 16384 slots covered.

```

验证集群状态

```shell
redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER INFO
redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER SLOTS
redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER NODES
```

控制台输出

```shell
[root@javaevn ~]# redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER INFO
Warning: Using a password with '-a' or '-u' option on the command line interface may not be safe.
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
cluster_known_nodes:6
cluster_size:3
cluster_current_epoch:6
cluster_my_epoch:1
cluster_stats_messages_ping_sent:155
cluster_stats_messages_pong_sent:147
cluster_stats_messages_sent:302
cluster_stats_messages_ping_received:142
cluster_stats_messages_pong_received:155
cluster_stats_messages_meet_received:5
cluster_stats_messages_received:302
total_cluster_links_buffer_limit_exceeded:0
[root@javaevn ~]# redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER SLOTS
Warning: Using a password with '-a' or '-u' option on the command line interface may not be safe.
1) 1) (integer) 0
   2) (integer) 5460
   3) 1) "192.168.11.66"
      2) (integer) 6379
      3) "e8d317994907ddaa5b6289e60f9561731d9a7b24"
      4) (empty array)
   4) 1) "192.168.11.66"
      2) (integer) 6384
      3) "d846b253cf715bc5c60d9de715509db3e62c75b7"
      4) (empty array)
2) 1) (integer) 5461
   2) (integer) 10922
   3) 1) "192.168.11.66"
      2) (integer) 6380
      3) "afcc41d62f7b256b25cde1099238cebc352b28ba"
      4) (empty array)
   4) 1) "192.168.11.66"
      2) (integer) 6382
      3) "5233816bf9dd5d54f2ff3fd51ec5a23dbe33f38c"
      4) (empty array)
3) 1) (integer) 10923
   2) (integer) 16383
   3) 1) "192.168.11.66"
      2) (integer) 6381
      3) "54a6692c1a8a5caa25a01e680090253add065977"
      4) (empty array)
   4) 1) "192.168.11.66"
      2) (integer) 6383
      3) "c5f956ba72c322eb47e743ca1196316b8112c6b5"
      4) (empty array)
[root@javaevn ~]# redis-cli -c -h 192.168.11.66 -p 6379 -a redis CLUSTER NODES
Warning: Using a password with '-a' or '-u' option on the command line interface may not be safe.
d846b253cf715bc5c60d9de715509db3e62c75b7 192.168.11.66:6384@16384 slave e8d317994907ddaa5b6289e60f9561731d9a7b24 0 1743647528280 1 connected
afcc41d62f7b256b25cde1099238cebc352b28ba 192.168.11.66:6380@16380 master - 0 1743647530301 2 connected 5461-10922
c5f956ba72c322eb47e743ca1196316b8112c6b5 192.168.11.66:6383@16383 slave 54a6692c1a8a5caa25a01e680090253add065977 0 1743647528000 3 connected
5233816bf9dd5d54f2ff3fd51ec5a23dbe33f38c 192.168.11.66:6382@16382 slave afcc41d62f7b256b25cde1099238cebc352b28ba 0 1743647529000 2 connected
54a6692c1a8a5caa25a01e680090253add065977 192.168.11.66:6381@16381 master - 0 1743647529291 3 connected 10923-16383
e8d317994907ddaa5b6289e60f9561731d9a7b24 192.168.11.66:6379@16379 myself,master - 0 1743647527000 1 connected 0-5460
```

可以看到 Redis 集群的状态正常，可以正常工作，所有哈希槽（0-16383）都已分配且正常。集群中有 3 个节点，且都是主节点，在服务哈希槽。

哈希槽被均匀分配到 3 个主节点：

- 192.168.11.66:6379 负责槽范围 [0-5460]
- 192.168.11.66:6380 负责槽范围 [5461-10922]
- 192.168.11.66:6381 负责槽范围 [10923-16383]

集群中还有 3 个从节点：

- 192.168.11.66:6384 对应主节点 6379
- 192.168.11.66:6382 对应主节点 6380
- 192.168.11.66:6383 对应主节点 6381

！！！ Redis 官方建议在生产环境中使用至少 6 个节点（3 主 3 从）来构建集群。


### 集群访问IP
```shell

# 每个集群节点的 cluster-announce-ip 只能填写一个 IP，电脑ip变了更换这个ip
# 192.168.0.9 是要替换的目标ip，192.168.11.66 是新IP
find /usr/local/redis/redis-7.0.2*/ -maxdepth 1 -type f \( -name redis.conf -o -name nodes.conf -o -name node.conf \) -exec sed -E -i".bak.$(date +%Y%m%d-%H%M%S)" \
  -e 's/^([[:space:]]*cluster-announce-ip[[:space:]]+)192\.168\.0\.9([[:space:]]|$)/\1''192.168.11.66\2/' \
  -e 's/^([[:xdigit:]]{40}[[:space:]]+)192\.168\.0\.9:/\1''192.168.11.66:/' {} +
# 然后重启集群测试
redis-cli -c -h 192.168.0.9   -p 6380 -a redis --askpass CLUSTER INFO
# 这个必须能成功才算改好
redis-cli -c -h 192.168.11.66 -p 6380 -a redis --askpass CLUSTER INFO

```

### 重启集群
```shell
systemctl restart redis     && systemctl status redis
systemctl restart redis6380 && systemctl status redis6380
systemctl restart redis6381 && systemctl status redis6381
systemctl restart redis6382 && systemctl status redis6382
systemctl restart redis6383 && systemctl status redis6383
systemctl restart redis6384 && systemctl status redis6384
```

## 部署 Openjdk8

```shell
# ！！！ 在后期部署 es 过程中发现，Openjdk8 不宜部署在 root 目录下
sudo mkdir -p /usr/local/jdk/openjdk8 && cd /usr/local/jdk/openjdk8

curl -o OpenJDK8U-jdk_x64_linux_hotspot_8u372b08.tar.gz https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u422-b05/OpenJDK8U-jdk_x64_linux_hotspot_8u422b05.tar.gz

tar zxvf OpenJDK8U-jdk_x64_linux_hotspot_8u422b05.tar.gz
cd jdk8u422-b05

sudo vi /etc/profile
#在文件末尾添加：
export JAVA_HOME=/usr/local/jdk/openjdk8/jdk8u422-b05
export PATH=$JAVA_HOME/bin:$PATH
#使配置生效
source /etc/profile

vi ~/.bashrc
#在文件末尾添加：
export JAVA_HOME=/usr/local/jdk/openjdk8/jdk8u422-b05
export PATH=$JAVA_HOME/bin:$PATH
#使配置生效
source ~/.bashrc

#验证
java -version
```

## 部署 Maven 3.9.9

```shell
# ！！！ 不宜部署在 root 目录下
sudo mkdir -p /usr/local/maven && cd /usr/local/maven

curl -o apache-maven-3.9.9-bin.tar.gz https://dlcdn.apache.org/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.tar.gz

tar zxvf apache-maven-3.9.9-bin.tar.gz
cd apache-maven-3.9.9

sudo vi /etc/profile
#在文件末尾添加：
export M2_HOME=/usr/local/maven/apache-maven-3.9.9
export PATH=$M2_HOME/bin:$PATH
#使配置生效
source /etc/profile

vi ~/.bashrc
#在文件末尾添加：
export M2_HOME=/usr/local/maven/apache-maven-3.9.9
export PATH=$M2_HOME/bin:$PATH
#使配置生效
source ~/.bashrc

#验证
mvn -version

#设置 localRepository 
vi /usr/local/maven/apache-maven-3.9.9/conf/settings.xml
#调整为如下内容
<localRepository>/usr/local/maven/apache-maven-3.9.9/.m2/repository</localRepository>
```

## 部署 Nacos 2.4.3

```shell
sudo mkdir -p /usr/local/nacos && cd /usr/local/nacos
curl -o nacos-2.4.3.tar.gz https://github.com/alibaba/nacos/releases/download/2.4.3/nacos-server-2.4.3.tar.gz
tar zxvf nacos-server-2.4.3.tar.gz
cd nacos

#配置数据库
#导入脚本
sudo mariadb -u root -p -e "CREATE DATABASE nacos;"
sudo mariadb -u root -p nacos < /usr/local/nacos/nacos/conf/mysql-schema.sql

#配置数据库
vi /usr/local/nacos/nacos/conf/application.properties
#调整后的配置如下
#*************** Config Module Related Configurations ***************#
### If use MySQL as datasource:
### Deprecated configuration property, it is recommended to use `spring.sql.init.platform` replaced.
spring.datasource.platform=mysql
# spring.sql.init.platform=mysql

### Count of DB:
db.num=1

### Connect URL of DB:
db.url.0=jdbc:mysql://192.168.11.66:3306/nacos?characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useUnicode=true&useSSL=false&serverTimezone=UTC
db.user.0=root
db.password.0=root

#开机自启
sudo tee /etc/systemd/system/nacos.service <<EOF
[Unit]
Description=Nacos Server
After=network.target mariadb

[Service]
Type=forking
User=root
WorkingDirectory=/usr/local/nacos/nacos
Environment="JAVA_HOME=/usr/local/jdk/openjdk8/jdk8u422-b05"
Environment="NACOS_HOME=/usr/local/nacos/nacos"
ExecStart=/bin/bash /usr/local/nacos/nacos/bin/startup.sh -m standalone
ExecStop=/bin/bash /usr/local/nacos/nacos/bin/shutdown.sh
Restart=on-failure
StandardOutput=file:/usr/local/nacos/nacos/output.log

[Install]
WantedBy=multi-user.target
EOF

#重新加载systemd配置并设置开机自启
sudo systemctl daemon-reload && sudo systemctl enable nacos
#启动Nacos服务（这里看状态可能是：Active: failed，能访问就行）
sudo systemctl restart nacos && sudo systemctl status nacos

#防火墙开放端口
sudo firewall-cmd --permanent --add-port=8848/tcp
sudo firewall-cmd --reload
#查看开放的端口列表
firewall-cmd --list-port

#命名方式、单机模式启动
#bin/startup.sh -m standalone

#如果无法自动启动，则可手动启动
#打开一个新的ssh窗口执行
/usr/local/nacos/nacos/bin/startup.sh -m standalone

#查看启动日志
tail -f /usr/local/nacos/nacos/logs/start.out -n 500
#或
tail -f /usr/local/nacos/nacos/output.log -n 500

#验证是否启动
curl -L 127.0.0.1:8484/nacos/index.html
```

## 部署 xxl-job

```shell
sudo mkdir -p /usr/local/xxljob && cd /usr/local/xxljob

curl -o xxl-job-2.4.1.tar.gz https://github.com/xuxueli/xxl-job/archive/refs/tags/2.4.1.tar.gz

tar zxvf xxl-job-2.4.1.tar.gz
cd xxl-job-2.4.1

#配置数据库
#导入脚本
sudo mariadb -u root -p -e "CREATE DATABASE xxl_job;"
sudo mariadb -u root -p xxl_job < /usr/local/xxljob/xxl-job-2.4.1/doc/db/tables_xxl_job.sql

#修改 xxl_job 配置
vi /usr/local/xxljob/xxl-job-2.4.1/xxl-job-admin/src/main/resources/application.properties
#调整端口：server.port=9997
#调整数据库配置如下：
### xxl-job, datasource
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/xxl_job?useUnicode=true&characterEncoding=UTF-8&autoReconnect=true&serverTimezone=Asia/Shanghai
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

#修改执行器配置
vi /usr/local/xxljob/xxl-job-2.4.1/xxl-job-executor-samples/xxl-job-executor-sample-springboot/src/main/resources/application.properties
#调整如下配置：
# web port
server.port=9998
### xxl-job admin address list, such as "http://address" or "http://address01,http://address02"
xxl.job.admin.addresses=http://192.168.11.66:9997/xxl-job-admin

#防火墙开放端口
sudo firewall-cmd --permanent --add-port=9997/tcp
sudo firewall-cmd --reload
#查看开放的端口列表
firewall-cmd --list-port

#启动 xxl_job，先启动调度中心 xxl-job-admin，因为执行器启动后需要向调度中心注册
cd /usr/local/xxljob/xxl-job-2.4.1/xxl-job-admin && mvn spring-boot:run -Dspring-boot.run.arguments=--spring.profiles.active=prod
# xxl-job-admin 启动成功后在启动 xxl-job-executor
cd /usr/local/xxljob/xxl-job-2.4.1/xxl-job-executor-samples/xxl-job-executor-sample-springboot && mvn spring-boot:run -Dspring-boot.run.arguments=--spring.profiles.active=prod

#开机自启 xxl_job_admin
sudo tee /etc/systemd/system/xxl_job_admin.service <<EOF
[Unit]
Description=XXL-Job Admin Service
After=network.target mariadb

[Service]
Type=forking
User=root
WorkingDirectory=/usr/local/xxljob/xxl-job-2.4.1/xxl-job-admin
Environment="JAVA_HOME=/usr/local/jdk/openjdk8/jdk8u422-b05"
ExecStart=/usr/local/maven/apache-maven-3.9.9/bin/mvn spring-boot:run -Dspring-boot.run.arguments=--spring.profiles.active=prod
ExecStop=/bin/kill -s TERM $MAINPID
# Restart=on-failure
StandardOutput=file:/usr/local/xxljob/xxl-job-2.4.1/xxl-job-admin/output.log

[Install]
WantedBy=multi-user.target
EOF
#开机自启 xxl_job_executor
sudo tee /etc/systemd/system/xxl_job_executor.service <<EOF
[Unit]
Description=XXL-Job Executor Service
After=network.target xxl_job_admin

[Service]
Type=forking
User=root
WorkingDirectory=/usr/local/xxljob/xxl-job-2.4.1/xxl-job-executor-samples/xxl-job-executor-sample-springboot
Environment="JAVA_HOME=/usr/local/jdk/openjdk8/jdk8u422-b05"
ExecStart=/usr/local/maven/apache-maven-3.9.9/bin/mvn spring-boot:run -Dspring-boot.run.arguments=--spring.profiles.active=prod
ExecStop=/bin/kill -s TERM $MAINPID
# Restart=on-failure
ExecStartPre=/bin/sleep 30
StandardOutput=file:/usr/local/xxljob/xxl-job-2.4.1/xxl-job-executor-samples/xxl-job-executor-sample-springboot/output.log

[Install]
WantedBy=multi-user.target
EOF

sudo touch /usr/local/xxljob/xxl-job-2.4.1/xxl-job-admin/output.log
sudo chmod -R 755 /usr/local/xxljob/xxl-job-2.4.1/xxl-job-admin/output.log

#重新加载systemd配置
sudo systemctl daemon-reload
#设置开机启动并启动服务，然后查看服务状态（Active: failed 没所谓）
sudo systemctl enable xxl_job_admin     && sudo systemctl restart xxl_job_admin     && sudo systemctl status xxl_job_admin
sudo systemctl enable xxl_job_executor  && sudo systemctl restart xxl_job_executor  && sudo systemctl status xxl_job_executor

#如果启不来，则可手动启动
cd /usr/local/xxljob/xxl-job-2.4.1/xxl-job-admin                                                && nohup /usr/local/maven/apache-maven-3.9.9/bin/mvn spring-boot:run -Dspring-boot.run.arguments=--spring.profiles.active=prod > /usr/local/xxljob/xxl-job-2.4.1/xxl-job-admin/output.log 2>&1 &
# xxl-job-admin 启动成功后在启动 xxl-job-executor
cd /usr/local/xxljob/xxl-job-2.4.1/xxl-job-executor-samples/xxl-job-executor-sample-springboot  && nohup /usr/local/maven/apache-maven-3.9.9/bin/mvn spring-boot:run -Dspring-boot.run.arguments=--spring.profiles.active=prod > /usr/local/xxljob/xxl-job-2.4.1/xxl-job-executor-samples/xxl-job-executor-sample-springboot/output.log 2>&1 &

#查看日志
tail /usr/local/xxljob/xxl-job-2.4.1/xxl-job-admin/output.log -f -n 500
tail /usr/local/xxljob/xxl-job-2.4.1/xxl-job-executor-samples/xxl-job-executor-sample-springboot/output.log -f -n 500
```

## 部署 RocketMQ 5.x

```shell
sudo mkdir -p /usr/local/rocketmq && cd /usr/local/rocketmq

curl -o rocketmq-all-5.3.1-bin-release.zip https://dist.apache.org/repos/dist/release/rocketmq/5.3.1/rocketmq-all-5.3.1-bin-release.zip

yum install -y unzip

unzip rocketmq-all-5.3.1-bin-release.zip

cd rocketmq-all-5.3.1-bin-release

#权限设置
chmod a+x /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/bin/mqnamesrv
chmod a+x /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/bin/mqbroker

#仪表盘部署
yum install -y git
git clone https://github.com/apache/rocketmq-dashboard.git
cd /usr/local/rocketmq/rocketmq-dashboard
vi /usr/local/rocketmq/rocketmq-dashboard/src/main/resources/application.yml
#端口改为 8181（server.port）
#nameser 地址改为自己的IP地址
rocketmq:
  config:
    # if this value is empty,use env value rocketmq.config.namesrvAddr  NAMESRV_ADDR | now, default localhost:9876
    # configure multiple namesrv addresses to manage multiple different clusters
    namesrvAddrs:
      - 192.168.11.66:9876

#开机自启 rocketmq_mqnamesrv
sudo tee /etc/systemd/system/rocketmq_namesrv.service <<EOF
[Unit]
Description=RocketMQ Namesrv Service
After=network.target remote-fs.target nss-lookup.target

[Service]
Type=forking
#Type=simple
User=root
WorkingDirectory=/usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/
Environment="JAVA_HOME=/usr/local/jdk/openjdk8/jdk8u422-b05"
ExecStart=/usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/bin/mqnamesrv
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s QUIT $MAINPID
#Restart=on-failure
StartLimitInterval=60
StartLimitBurst=5
TimeoutStartSec=0
StandardOutput=file:/usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/namesrv/output.log
StandardError=file:/usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/namesrv/error.log
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

#开机自启 rocketmq_broker
sudo tee /etc/systemd/system/rocketmq_broker.service <<EOF
[Unit]
Description=RocketMQ Broker Service
After=network.target rocketmq_namesrv

[Service]
Type=forking
User=root
WorkingDirectory=/usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/
Environment="JAVA_HOME=/usr/local/jdk/openjdk8/jdk8u422-b05"
ExecStart=/usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/bin/mqbroker -c /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/conf/broker.conf -n 192.168.11.66:9876
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s QUIT $MAINPID
#Restart=on-failure
StartLimitInterval=60
StartLimitBurst=5
TimeoutStartSec=0
ExecStartPre=/bin/sleep 10
StandardOutput=file:/usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/broker/output.log
StandardError=file:/usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/broker/error.log
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

#Dashboard 连接已开启 authenticationEnabled 的 Broker，使用独立的普通用户 rocketmq2
#以 root 执行。首次部署时生成密钥；后续重启复用此文件
if [ ! -e /etc/rocketmq-dashboard.env ]; then
  (umask 077 && printf 'ROCKETMQ_CONFIG_ACCESSKEY=rocketmq2\nROCKETMQ_CONFIG_SECRETKEY=%s\n' "$(openssl rand -hex 24)" > /etc/rocketmq-dashboard.env)
fi
#确保 conf/tools.yml 已配置有管理用户权限的 mqadmin 凭据
#仅在 Broker 尚无 rocketmq2 时执行创建，收到成功提示后再启动 Dashboard
(
  . /etc/rocketmq-dashboard.env
  export JAVA_HOME=/usr/local/jdk/openjdk8/jdk8u422-b05
  cd /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release && sh bin/mqadmin createUser -b 192.168.11.66:10911 -u "$ROCKETMQ_CONFIG_ACCESSKEY" -p "$ROCKETMQ_CONFIG_SECRETKEY" -t Normal
)

#开机自启 rocketmq_dashboard
sudo tee /etc/systemd/system/rocketmq_dashboard.service <<EOF
[Unit]
Description=RocketMQ Dashboard Service
After=network.target rocketmq_namesrv rocketmq_broker

[Service]
Type=simple
User=root
EnvironmentFile=/etc/rocketmq-dashboard.env
WorkingDirectory=/usr/local/rocketmq/rocketmq-dashboard
Environment="JAVA_HOME=/usr/local/jdk/openjdk8/jdk8u422-b05"
ExecStart=/usr/local/maven/apache-maven-3.9.9/bin/mvn spring-boot:run
ExecStop=/bin/kill -s TERM $MAINPID
#Restart=on-failure
StartLimitInterval=60
StartLimitBurst=5
TimeoutStartSec=0
ExecStartPre=/bin/sleep 30
StandardOutput=file:/usr/local/rocketmq/rocketmq-dashboard/logs/output.log
StandardError=file:/usr/local/rocketmq/rocketmq-dashboard/logs/error.log

[Install]
WantedBy=multi-user.target
EOF

#已有的 forking 版服务可保留主文件，通过以下覆盖配置切换（192.168.11.66 采用此方式）
#新装已使用上面的 simple 配置时可跳过
sudo mkdir -p /etc/systemd/system/rocketmq_dashboard.service.d
sudo tee /etc/systemd/system/rocketmq_dashboard.service.d/10-dashboard.conf <<'EOF'
[Service]
Type=simple
EnvironmentFile=/etc/rocketmq-dashboard.env
EOF

#创建好日志文件
sudo chmod -R 755 /usr/local/rocketmq
touch /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/namesrv/output.log && touch /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/namesrv/error.log
touch /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/broker/output.log && touch /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/broker/error.log
touch /usr/local/rocketmq/rocketmq-dashboard/logs/output.log && touch /usr/local/rocketmq/rocketmq-dashboard/logs/error.log

#重新加载服务的配置文件
sudo systemctl daemon-reload

#启用开机启动，启动服务，查看服务状态（若启动不来则手动启动，先启动 namesrv、namesrv 启动成功后再启动 broker，而后在启动 rocketmq_dashboard)
sudo systemctl enable rocketmq_namesrv   && sudo systemctl restart rocketmq_namesrv   && sudo systemctl status rocketmq_namesrv
sudo systemctl enable rocketmq_broker    && sudo systemctl restart rocketmq_broker    && sudo systemctl status rocketmq_broker
sudo systemctl enable rocketmq_dashboard && sudo systemctl restart rocketmq_dashboard && sudo systemctl status rocketmq_dashboard

#仅修改 Dashboard 配置时，只重启 Dashboard
sudo systemctl daemon-reload && sudo systemctl restart rocketmq_dashboard
#确认 Type=simple、ActiveState=active、SubState=running，MainPID 为前台 Maven 进程
systemctl show rocketmq_dashboard -p Type -p ActiveState -p SubState -p MainPID
#等待 8181 开始监听，再查询集群；status 应为 0，结果应包含 192.168.11.66:10911
curl -sS http://192.168.11.66:8181/cluster/list.query

#停止
systemctl stop rocketmq_broker
systemctl stop rocketmq_namesrv
systemctl stop rocketmq_dashboard

#如果无法自动启动，则可手动启动
#打开一个新的ssh窗口执行
nohup /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/bin/mqnamesrv > /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/namesrv/output.log 2>&1 &
#打开一个新的ssh窗口执行
nohup /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/bin/mqbroker -c /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/conf/broker.conf -n 192.168.11.66:9876 > /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/broker/output.log 2>&1 &
#打开一个新的ssh窗口执行；手动启动 Dashboard 时先加载同一份 Broker 凭据
set -a
. /etc/rocketmq-dashboard.env
set +a
cd /usr/local/rocketmq/rocketmq-dashboard && nohup /usr/local/maven/apache-maven-3.9.9/bin/mvn spring-boot:run > /usr/local/rocketmq/rocketmq-dashboard/logs/output.log 2>&1 &

#查看 rocketmq 相关进程
ps -ef | grep rocketmq
#通过端口查看
sudo netstat -tulnp | grep 8181
# 推介使用这个
sudo ss -tnlp | grep :8181
sudo lsof -i :8181
# 查找进程信息，21941 是进程id
ps -p 21941 -o pid,comm,user
# 杀死进程
kill -9 21941

#查看 rocketmq 相关日志
tail /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/namesrv/output.log -f -n 500
tail /usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/logs/broker/output.log -f -n 500
tail /usr/local/rocketmq/rocketmq-dashboard/logs/output.log -f -n 500

# 停止 mqnamesrv
/usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/bin/mqshutdown mqnamesrv
# 停止 broker
/usr/local/rocketmq/rocketmq-all-5.3.1-bin-release/bin/mqshutdown broker

#卸载服务(如果需要的话)
sudo systemctl disable rocketmq_broker
sudo systemctl disable rocketmq_namesrv
sudo systemctl disable rocketmq_dashboard

```

### 杀死进程

```shell

# 杀死 rocketmq-dashboard，8181 是端口
kill -9 $(lsof -t -i:8181)

```

## 部署 Elasticsearch 7.17.25、openjdk-11

官方文档：https://www.elastic.co/guide/en/elasticsearch/reference/7.17/targz.html#targz-runninghttps://www.elastic.co/guide/en/elasticsearch/reference/7.17/targz.html#targz-running

```shell
#采用 root 用户登陆进行如下操作
sudo adduser es
sudo passwd es
#直接在/etc/sudoers文件中授权，使用visudo编辑sudoers文件
sudo visudo
#添加授权条目，末尾追加以下内容
# es 用户执行sudo需输入密码
# es ALL=(ALL) ALL
# es 用户执行sudo无需输入密码
es ALL=(ALL) NOPASSWD: ALL
#为sudo命令设置环境变量
Defaults    env_keep += "PATH"
#es用户执行sudo命令时可以继承环境变量
Defaults:es env_reset
Defaults:es env_keep += "JAVA_HOME PATH M2_HOME"
Defaults:es secure_path = /sbin:/bin:/usr/sbin:/usr/bin

#采用 es 账户登陆 centos 进行操作
sudo mkdir -p /home/es/soft/elasticsearchv7.17.25 && cd /home/es/soft/elasticsearchv7.17.25

#手动下载并安装 RPM
sudo wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.17.25-linux-x86_64.tar.gz
#sudo wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.17.25-linux-x86_64.tar.gz.sha512
#sudo shasum -a 512 -c elasticsearch-7.17.25-linux-x86_64.tar.gz.sha512 
sudo tar -xzf elasticsearch-7.17.25-linux-x86_64.tar.gz

# 将目录复制三份，作为三个节点，对应配置 ES 集群的三个实例
sudo cp -R elasticsearch-7.17.25 elasticsearchv7.17.25_node_1
sudo cp -R elasticsearch-7.17.25 elasticsearchv7.17.25_node_2
sudo mv    elasticsearch-7.17.25 elasticsearchv7.17.25_node_3
# 以 root 用户启动不了 ES，这里授权给 es 用户
sudo chown -R es elasticsearchv7.17.25_node_*

#备份 es 配置
sudo mv /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1/config/elasticsearch.yml /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1/config/elasticsearch.yml_def
sudo mv /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_2/config/elasticsearch.yml /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_2/config/elasticsearch.yml_def
sudo mv /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_3/config/elasticsearch.yml /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_3/config/elasticsearch.yml_def

#准备目录，更改目录的所有者和组，更改目录权限
sudo chown -R es:es /home/es/soft/elasticsearchv7.17.25 && sudo chmod -R 755 /home/es/soft/elasticsearchv7.17.25

#准备配置
#Master-only 节点（node1），在生产环境中，通常至少有三个Master节点，以确保任意两个节点失效时仍然可以形成多数派（quorum）。
sudo tee /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1/config/elasticsearch.yml <<EOF
# elasticsearchv7.17.25_node_1
cluster.name: javaevn-elasticsearchv7.17.25
node.name: node1
node.master: true
node.data: false
node.ingest: false
path.data: /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1/data
path.logs: /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1/logs
network.host: 0.0.0.0
http.port: 9200
transport.port: 9300
discovery.type: zen #发现类型，这里使用zen表示基于Zen Discovery的发现机制。
discovery.seed_hosts: ["127.0.0.1:9300","127.0.0.1:9301","127.0.0.1:9302"]
cluster.initial_master_nodes: ["node1"]
action.auto_create_index: false
EOF

#Data-only 节点（node2）
sudo tee /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_2/config/elasticsearch.yml <<EOF
# elasticsearchv7.17.25_node_2
cluster.name: javaevn-elasticsearchv7.17.25
node.name: node2
node.master: false
node.data: true
node.ingest: false
path.data: /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_2/data
path.logs: /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_2/logs
network.host: 0.0.0.0
http.port: 9201
transport.port: 9301
discovery.type: zen #发现类型，这里使用zen表示基于Zen Discovery的发现机制。
discovery.seed_hosts: ["127.0.0.1:9300","127.0.0.1:9301","127.0.0.1:9302"]
action.auto_create_index: false
EOF

#Ingest-only 节点（node3）
sudo tee /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_3/config/elasticsearch.yml <<EOF
# elasticsearchv7.17.25_node_3
cluster.name: javaevn-elasticsearchv7.17.25
node.name: node3
node.master: false
node.data: false
node.ingest: true
path.data: /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_3/data
path.logs: /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_3/logs
network.host: 0.0.0.0
http.port: 9202
transport.port: 9302
discovery.type: zen #发现类型，这里使用zen表示基于Zen Discovery的发现机制。
discovery.seed_hosts: ["127.0.0.1:9300","127.0.0.1:9301","127.0.0.1:9302"]
action.auto_create_index: false
EOF

#检查配置项
sudo egrep -v "^#|^$" /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1/config/elasticsearch.yml

#elasticsearch 7 要求 jdk11，这里进行部署
# ！！！ 在后期部署 es 过程中发现，Openjdk8 不宜部署在 root 目录下
sudo mkdir -p /usr/local/jdk/openjdk11 && cd /usr/local/jdk/openjdk11
wget OpenJDK11U-jdk_x64_linux_hotspot_11.0.24_8.tar.gz https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.24%2B8/OpenJDK11U-jdk_x64_linux_hotspot_11.0.24_8.tar.gz
tar zxvf OpenJDK11U-jdk_x64_linux_hotspot_11.0.24_8.tar.gz
cd jdk-11.0.24+8

#系统级别的环境变量，这里只是 es 用户需要 jdk11，因此这一不可以不设置
sudo vi /etc/profile
#在文件末尾添加：
export ES_JAVA_HOME=/usr/local/jdk/openjdk11/jdk-11.0.24+8
export PATH=$ES_JAVA_HOME/bin:$PATH
#使配置生效
source /etc/profile

# 用户级别的环境（推荐设置）
vi ~/.bashrc 
#在文件末尾添加：
export ES_JAVA_HOME=/usr/local/jdk/openjdk11/jdk-11.0.24+8
export PATH=$ES_JAVA_HOME/bin:$PATH
#使配置生效
source ~/.bashrc

#验证
java -version

# 调整文件描述符限制
sudo vi /etc/security/limits.conf
# 文件末尾添加以下行
es hard nofile 65536
es soft nofile 65536
# 编辑完limits.conf文件后，需要重启系统或重新登录以使新的限制生效，验证描述符：
ulimit -n

#调整 vm.max_map_count 参数
sudo vi /etc/sysctl.conf
# 文件末尾添加以下行
vm.max_map_count=262144
#使配置生效
sudo sysctl -p

#启动 node1，不用 sudo
/home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1/bin/elasticsearch
/home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_2/bin/elasticsearch
/home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_3/bin/elasticsearch

#开机自启 elasticsearch 7 集群
#Elasticsearch_v7.17.25_1
sudo tee /etc/systemd/system/elasticsearch_v7.17.25_1.service <<EOF
[Unit]
Description=Elasticsearch_v7.17.25_1 Service
After=network.target

[Service]
User=es
Group=es
WorkingDirectory=/home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1
ExecStart=/home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1/bin/elasticsearch
TimeoutStartSec=0
Restart=on-failure
RestartSec=30
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF
#Elasticsearch_v7.17.25_2
sudo tee /etc/systemd/system/elasticsearch_v7.17.25_2.service <<EOF
[Unit]
Description=Elasticsearch_v7.17.25_2 Service
After=network.target

[Service]
User=es
Group=es
WorkingDirectory=/home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_2
ExecStart=/home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_2/bin/elasticsearch
TimeoutStartSec=0
Restart=on-failure
RestartSec=30
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF
##Elasticsearch_v7.17.25_3
sudo tee /etc/systemd/system/elasticsearch_v7.17.25_3.service <<EOF
[Unit]
Description=Elasticsearch_v7.17.25_3 Service
After=network.target

[Service]
User=es
Group=es
WorkingDirectory=/home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_3
ExecStart=/home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_3/bin/elasticsearch
TimeoutStartSec=0
Restart=on-failure
RestartSec=30
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
EOF

#使配置生效
sudo systemctl daemon-reload
#启用并启动服务
sudo systemctl enable elasticsearch_v7.17.25_1 && sudo systemctl start elasticsearch_v7.17.25_1 && sudo systemctl status elasticsearch_v7.17.25_1
sudo systemctl enable elasticsearch_v7.17.25_2 && sudo systemctl start elasticsearch_v7.17.25_2 && sudo systemctl status elasticsearch_v7.17.25_2
sudo systemctl enable elasticsearch_v7.17.25_3 && sudo systemctl start elasticsearch_v7.17.25_3 && sudo systemctl status elasticsearch_v7.17.25_3

# 访问验证
http://192.168.11.66:9200/_cat/nodes
http://192.168.11.66:9200/_nodes

#安装插件
#官方文档：https://www.elastic.co/guide/en/elasticsearch/plugins/7.17/installation.html
sudo /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1/bin/elasticsearch-plugin install analysis-icu
sudo /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_2/bin/elasticsearch-plugin install analysis-icu
sudo /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_3/bin/elasticsearch-plugin install analysis-icu

#查看日志
tail /home/es/soft/elasticsearchv7.17.25/elasticsearchv7.17.25_node_1/logs/javaevn-elasticsearchv7.17.25.log -f -n 500
```

### 问题处理

### org.elasticsearch.discovery.MasterNotDiscoveredException: null

主节点指定的名字要保证存在，别指定了不存在的节点名。

![image-20241030203008281](img.assets/image-20241030203008281.png)

## 部署 Skywalking 10.1.0

```shell
sudo mkdir -p /usr/local/skywalking && cd /usr/local/skywalking

wget https://dlcdn.apache.org/skywalking/10.1.0/apache-skywalking-apm-10.1.0.tar.gz

tar zxvf apache-skywalking-apm-10.1.0.tar.gz

cd apache-skywalking-apm-bin

#修改配置文件
vi /usr/local/skywalking/apache-skywalking-apm-bin/config/application.yml
#restHost 改为自己的ip地址
core:
  selector: ${SW_CORE:default}
  default:
    restHost: ${SW_CORE_REST_HOST:192.168.11.66}
#数据存储(默认是h2)修改为 elasticsearch，配置 elasticsearch的地址，命名空间，和用户名密码（没有则不需填写）
storage:
  selector: ${SW_STORAGE:elasticsearch}
  elasticsearch:
    namespace: ${SW_NAMESPACE:"collector_db_cluster"}
    clusterNodes: ${SW_STORAGE_ES_CLUSTER_NODES:192.168.11.66:9200}
    user: ${SW_ES_USER:""}
    password: ${SW_ES_PASSWORD:""}
#:wq保存退出

vi /usr/local/skywalking/apache-skywalking-apm-bin/webapp/application.yml
#修改端口号为18080，更改成本机的ip地址
serverPort: ${SW_SERVER_PORT:-18080}
# Comma seperated list of OAP addresses.
oapServices: ${SW_OAP_ADDRESS:-http://192.168.11.66:12800}

#开机自启
sudo tee /etc/systemd/system/skywalking.service <<EOF
[Unit]
Description=Skywalking 10.1.0 Server
After=network.target elasticsearch_v7.17.25_1 elasticsearch_v7.17.25_2 elasticsearch_v7.17.25_3

[Service]
Type=forking
User=root
WorkingDirectory=/usr/local/skywalking/apache-skywalking-apm-bin
Environment="JAVA_HOME=/usr/local/jdk/openjdk11/jdk-11.0.24+8"
Environment="SKYWALKING_HOME=/usr/local/skywalking/apache-skywalking-apm-bin/bin"
ExecStartPre=/bin/sleep 30
ExecStart=/bin/bash /usr/local/skywalking/apache-skywalking-apm-bin/bin/startup.sh
ExecStop=/bin/kill -s TERM $MAINPID
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF

#重新加载systemd配置，设置开机启动并启动服务，然后查看服务状态
sudo systemctl daemon-reload && sudo systemctl enable skywalking && sudo systemctl restart skywalking && sudo systemctl status skywalking

# 开机启动时，可能会由于es尚未启动完毕导致skywalking报错，待es启动完毕后重启一下skywalking
sudo systemctl restart skywalking && sudo systemctl status skywalking

#防火墙放行
firewall-cmd --zone=public --add-port=18080/tcp --permanent
firewall-cmd --zone=public --add-port=11800/tcp --permanent
firewall-cmd --zone=public --add-port=12800/tcp --permanent

#查看日志
tail -f /usr/local/skywalking/apache-skywalking-apm-bin/logs/skywalking-oap-server.log -n 500
tail -f /usr/local/skywalking/apache-skywalking-apm-bin/logs/oap.log -n 500
```

### 集成 spring-boot/spring-cloud

#### 引入依赖

```xml

<!--
<properties>
    <skywalking.version>9.4.0</skywalking.version>
</properties>
-->

<dependencies>
    <!-- skywalking -->
    <dependency>
        <groupId>org.apache.skywalking</groupId>
        <artifactId>apm-toolkit-trace</artifactId>
        <version>${skywalking.version}</version>
    </dependency>
    <dependency>
        <groupId>org.apache.skywalking</groupId>
        <artifactId>apm-toolkit-meter</artifactId>
        <version>${skywalking.version}</version>
    </dependency>
    <dependency>
        <groupId>org.apache.skywalking</groupId>
        <artifactId>apm-toolkit-logback-1.x</artifactId>
        <version>${skywalking.version}</version>
    </dependency>
</dependencies>

```


#### 配置 logback 日志

```xml

<configuration>
    <appender name="grpc" class="org.apache.skywalking.apm.toolkit.log.logback.v1.x.log.GRPCLogClientAppender">
        <encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
            <layout class="org.apache.skywalking.apm.toolkit.log.logback.v1.x.mdc.TraceIdMDCPatternLogbackLayout">
                <Pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%X{tid}] [%thread] %-5level %logger{36} -%msg%n</Pattern>
            </layout>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="grpc"/>
    </root>
</configuration>

```

#### Java-Agent 下载地址

https://dlcdn.apache.org/skywalking/java-agent/9.4.0/apache-skywalking-java-agent-9.4.0.tgz

#### JVM启动参数：idea Application -> Run -> EditConfigurations... 增加如下参数到 VM options 中

```shell
-javaagent:D:/soft/Program/skywalking/skywalking-agent/skywalking-agent.jar
-Dskywalking.agent.service_name=service-your-appname
-Dskywalking.collector.backend_service=http://192.168.11.66:11800

-javaagent:E:/soft/Program/skywalking/skywalking-agent-9.6.0/skywalking-agent.jar
-Dskywalking.agent.service_name=yzt-server
-Dskywalking.collector.backend_service=192.168.11.66:11800
```

#### 参考资料

https://skywalking.apache.org/zh/2020-04-19-skywalking-quick-start/

## 部署 RabbitMQ

### 安装 erlang

```shell
# git bash 连接远程主机，创建目录并进入目录
ssh -t root@192.168.11.66 'mkdir -p /usr/local/erlang && mkdir -p /usr/local/rabbitmq && cd /usr/local/erlang/ && pwd && ls -la && bash'

# 查看CPU架构/系统内核版本
uname -m
lscpu
cat /proc/cpuinfo | grep 'model name' | uniq
cat /proc/cpuinfo | grep 'architecture' | uniq
uname -r
uname -a
hostnamectl

# 安装所需的依赖
sudo yum update -y
sudo yum install logrotate openssl-libs libstdc++ ncurses-compat-libs libtinfo libz zlib

# 下载 Erlang（需下载 CentOS7 支持的版本， uname -r 命令显示：3.10.0-1160.119.1.el7.x86_64，因此我们下载 el7 的版本）
wget https://github.com/rabbitmq/erlang-rpm/releases/download/v25.3.2.16/erlang-25.3.2.16-1.el7.x86_64.rpm
# 安装 Erlang（如有不兼容版本需先行卸载，卸载方法见后续内容）
sudo rpm -i erlang-25.3.2.16-1.el7.x86_64.rpm
# 验证 Erlang
erl -v
# 或者
erl -eval 'erlang:display(erlang:system_info(otp_release)), halt().'

```

### 安装 rabbitmq

```shell
ssh -t root@192.168.11.66 'mkdir -p /usr/local/rabbitmq && cd /usr/local/rabbitmq/ && pwd && ls -la && bash'
# 下载 RabbitMQ（需下载 Erlang 支持的版本）
wget https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.10.25/rabbitmq-server-3.10.25-1.el8.noarch.rpm
wget https://github.com/rabbitmq/rabbitmq-server/releases/download/v3.10.25/rabbitmq-server-3.10.25-1.el8.noarch.rpm.asc
# 安装 RabbitMQ
sudo rpm --import https://www.rabbitmq.com/rabbitmq-release-signing-key.asc
sudo rpm -i rabbitmq-server-3.10.25-1.el8.noarch.rpm
# 配置，配置文件不存在则创建
sudo touch /etc/rabbitmq/rabbitmq.conf
sudo chown rabbitmq:rabbitmq /etc/rabbitmq/rabbitmq.conf
sudo chmod 644 /etc/rabbitmq/rabbitmq.conf
vim /etc/rabbitmq/rabbitmq.conf

# 优化最大打开文件限制，在文件末尾前面加入：rabbitmq(启动的用户名) - nofile 65535
vim /etc/security/limits.conf
# 查看 RabbitMQ 是以哪个用户身份启动的
cat /lib/systemd/system/rabbitmq-server.service | grep User
# 我的是：rabbitmq - nofile 65535

# 让 RabbitMQ Server 作为守护进程启动
systemctl enable rabbitmq-server
# 启动
systemctl start  rabbitmq-server
# 查看状态
systemctl status rabbitmq-server
# 停止
systemctl stop   rabbitmq-server
# 重启
systemctl restart   rabbitmq-server

# 添加web管理插件
rabbitmq-plugins enable rabbitmq_management
# 防火墙开放端口并重启防火墙
firewall-cmd --zone=public --add-port=5672/tcp --permanent
firewall-cmd --zone=public --add-port=15672/tcp --permanent
firewall-cmd --reload

# 新增用户，账号密码都设置为 admin
rabbitmqctl add_user admin admin
# 分配权限
rabbitmqctl set_user_tags admin administrator
# 浏览器访问管理界面
http://192.168.11.66:15672/#/

```

### 卸载 rabbitmq

```shell

# 卸载 RabbitMQ（！！！ 切记，一定要注意观察卸载的项目有哪些，包含依赖项等，避免误卸载掉不应该卸载的应用）
sudo yum remove rabbitmq-server
sudo rm -rf /usr/lib/rabbitmq/
sudo rm -rf /var/lib/rabbitmq/
sudo rm -rf /var/log/rabbitmq/
sudo rm -rf /etc/rabbitmq/
sudo yum remove erlang
sudo rm -rf /usr/lib/erlang/
sudo rm -rf /var/lib/erlang/
sudo rm -rf /var/log/erlang/
sudo rm -rf /etc/erlang/
sudo yum remove socat
sudo rm -rf /usr/lib/socat/
sudo rm -rf /var/lib/socat/
sudo rm -rf /var/log/socat/
sudo rm -rf /etc/socat/

```
## SkyWalking 9.6.0 工作台工作统计方法耗时

本环境由 Windows 上的 yzt-server 向 CentOS OAP 的 192.168.11.66:11800 上报。浏览器使用 [SkyWalking 服务列表](http://192.168.11.66:18080/General-Service/Services)。插件和 XML 安装在业务 JVM 所在机器。

1. 进入本文所在目录，确认同目录有 [工作统计规则 XML](./workbench-statistics.xml)。在 PowerShell 执行：

```powershell
$agent = 'E:/soft/Program/skywalking/skywalking-agent-9.6.0'
Copy-Item "$agent/optional-plugins/apm-customize-enhance-plugin-9.6.0.jar" "$agent/plugins/"
Copy-Item ./workbench-statistics.xml "$agent/config/"
```

2. 编辑 config/agent.config，确保以下键只配置一次。若业务运行在 CentOS，复制同版本插件至该机器 Agent 的 plugins 目录，XML 放入 config 并改用当地绝对路径。

```properties
plugin.customize.enhance_file=E:/soft/Program/skywalking/skywalking-agent-9.6.0/config/workbench-statistics.xml
```

3. IDEA 的 yzt-server 运行配置保留以下 VM options，与已有 dev 参数一起启动。已有进程需要重新启动，OAP 和 UI 无须重启。

```text
-javaagent:E:/soft/Program/skywalking/skywalking-agent-9.6.0/skywalking-agent.jar
-Dskywalking.agent.service_name=yzt-server
-Dskywalking.collector.backend_service=192.168.11.66:11800
```

4. 用有效账号打开 H5 工作台，检查 Network 里的 POST /businessH5WorkbenchWorkStatistics。进入服务列表，选择 yzt-server → Trace，选取包含请求时间的区间并按端点筛选。打开瀑布图，展开 Workbench/ 前缀的方法，查看起始时间、持续时间及子调用。分别核对部门角色、统计快照就绪、回退查询分支。父方法耗时包含子调用，只有实际执行的分支会出现。

5. 查不到 Trace 时，查看 Agent 的 logs 目录、时间范围与采样配置。在 Windows 执行 Test-NetConnection 192.168.11.66 -Port 11800。只有入口没有子节点时，检查 JVM 使用的 Agent 路径、插件、XML 读取权限及编译后签名。规则覆盖 Controller 入口、工作台聚合、任务统计缓存与统计服务中的已列方法；共享方法在其他接口调用时也会生成 Span。JDBC、缓存客户端及跨 JVM 调用依赖各自插件和上下文传播。升级后按新的字节码签名更新 XML，检查每段 Span 上限和采集开销。

6. 回退时恢复原 agent.config，移除本次新增的插件（其他规则共用时保留），重启业务 JVM。详见 [9.6.0 官方增强规则说明](https://skywalking.apache.org/docs/skywalking-java/v9.6.0/en/setup/service-agent/java-agent/customize-enhance-trace/)。
