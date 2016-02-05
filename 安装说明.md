Welcome to the shadowsocks-panel wiki!

Shadowsocks-panel Install.
==================

1. 复制 ./Data/Config.simple.php 文件并改名为 Config.php
2. 修改 Config.php 文件内配置
```
define('SITE_NAME', 'Your site name');
define('ENCRYPT_KEY', 'Encrypt Key');
define('COOKIE_KEY', 'Cookie Key');

Core\Database::register('mysql:dbname=DB_NAME;host=localhost;charset=UTF8', 'user', 'password');
```  
3. 在程序根目录执行 `composer install` ,如果没安装composer, 请执行 `php composer.phar install` 既程序附带的composer
4. 配置 nginx 配置
```
# 路由
if (!-e $request_filename) {
 rewrite (.*) /index.php last;
}
``` 
5. 导入数据库

6. 打开网站注册您的账户, 默认注册的第一个账户为 admin 账户,您也可以修改 `user_power` 表的uid字段修改或添加您的admin权限账户.