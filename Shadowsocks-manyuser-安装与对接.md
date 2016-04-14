## 1. 安装Shadowsocks-manyuser服务端

目前支持版本：  原版 `manyuser` , `UDP support manyuser` , `manyuser-rss`  shadowsocks mu，请选其一   
尚未支持的版本，请自行修改sql查询字符串即可与面板对接
```bash
# 版本1 （支持udp， 有点小问题，基本上一天会炸一次线程导致连不上数据库无法同步）
$ git clone -b manyuser https://github.com/sendya/shadowsocks-rm.git
$ cd shadowsocks-rm/shadowsocks

# 版本2 （原 shadowsocks py manyuser）
$ git clone -b manyuser https://github.com/sendya/shadowsocks.git
$ cd shadowsocks/shadowsocks

# 版本3 （*版 shadowsocks-R manyuser）
$ git clone -b manyuser-rss https://github.com/sendya/shadowsocks.git
$ cd shadowsocks/shadowsocks
```

### 2.1 CentOS:
```bash
$ yum install m2crypto python-setuptools
$ easy_install pip
```
### 2.2 Debian / Ubuntu:
```bash
$ apt-get install python-pip python-m2crypto
```
### 2.3 安装 cymysql支持
```bash
pip install cymysql
```

### 2.4 编辑多用户版配置文件
```bash
# 配置 数据库地址,数据库名,端口等..
$ vim ./Config.py
# 测试是否可以正常运行
$ python server.py
```
#### 2.5 多用户版`UDP support manyuser``支持UDP,请注意开放端口  
#### 2.6 多用户版`shadowsocks-R manyuser` 启动不需要带config.json配置文件

提供一个 `systemd` 服务脚本，写进 `/etc/systemd/system/shadowsocks-py.service` 即可，记得修改其中的运行用户组以及运行路径  

```systemd
[Unit]
Description=Shadowsocks Proxy Services(Py ManyUser)
After=syslog.target
After=network.target

[Service]
Type=simple
User=shadowsocks
Group=shadowsocks
WorkingDirectory=/home/shadowsocks
ExecStart=/usr/bin/python /home/shadowsocks/shadowsocks/server.py -c /home/shadowsocks/shadowsocks/config.json
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s QUIT $MAINPID
Restart=always
Environment="USER=shadowsocks","HOME=/home/shadowsocks"

[Install]
WantedBy=multi-user.target
```

需要修改的地方有：
`WorkingDirectory=/home/shadowsocks` , `ExecStart=后面参数` , `Environment=后面参数`


## 面板未支持的 shadowsocks manyuser 对接

将`shadowsocks`查询语句  
`port, u, d, transfer, enable, swtich` 修改对应  
`port, flow_up, flow_down, transfer, enable`