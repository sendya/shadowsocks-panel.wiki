将最新的 `releases` 下载并解压  
```bash
# 下载
$ wget https://github.com/sendya/shadowsocks-panel/releases/download/sspanel-v1.04/shadowsocks-panel-v1.04.zip -O shadowsocks-panel.zip
# 解压到 /home/wwwroot/shadowsocks-panel/
$ unzip -o -d /home/wwwroot/shadowsocks-panel/ shadowsocks-panel.zip
$ cd /home/wwwroot/shadowsocks-panel/
$ cp ./Data/Config.simple.php ./Data/Config.php
# 设定 Data 目录读写权限
chmod -R 777 ./Data/
# 配置数据库名及数据库账户密码
vim ./Data/Config.php

# 开始执行自动安装
php index.php install
```
**任何情况出现 `Permission denied` 请对该文件设定权限**  
**任何情况出现 `system()` 报错，请允许php函数 system**  


请将`nginx`/`apache`的 网站根目录路径指向到 `Public` 而不是 `shadowsocks-panel` 目录。
[Nginx 配置例子](#set-nginx)

选择1. 配置`nginx`伪静态规则
```nginx
if (!-e $request_filename) {
    rewrite (.*) /index.php last;
}
```
选择2. 配置`apache`伪静态规则
```apache
RewriteEngine On

RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [L]
```


配置`CRON`计划任务
```bash
$ crontab -l
$ * * * * * /usr/bin/curl https://domain.com/cron
# 保存退出
```

其他
-----
### 面板管理员设置
> 1. 可以在数据库表中`admin`表新增记录 `uid` 为你的账号uid， id无需填写  
> 2. 在后台 “用户管理” 中编辑用户，选择 `是管理员` 则将此账户设定为管理员  
> 3. 全新安装的面板系统，默认第一个注册的账户是管理员。  

### 全部账户启用
```sql
UPDATE `member` SET enable=1 WHERE 1=1
```
### 全部账户设定到期时间
```sql
UPDATE `member` SET expireTime=时间戳 WHERE 1=1
```
_请将时间戳 替换为unix时间戳（数字）_

<a href="#set-nginx" id="#set-nginx">nginx 配置例子</a>
```nginx
server{
    listen 80;
    server_name sscat.it www.sscat.it;
    access_log /home/wwwlogs/sscat_nginx.log combined;
    index index.html index.htm index.php;
    
    if (!-e $request_filename) {
        rewrite (.*) /index.php last;
    }
	root /home/wwwroot/shadowsocks-panel/Public;
	location ~ .*\.(php|php5)?$  {
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        include fastcgi.conf;
    }
}
```

<a href="#composer-cdn">composer 国内源</a>

在根目录文件 `composer.json` 内最底部的 `}` 之内添加下面这一段。即可在国内享受快速的`composer`下载..
```json
,
   "repositories": {
    "packagist": {
       "type": "composer",
        "url": "http://packagist.phpcomposer.com"
    }
   }
```