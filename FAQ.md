Q. 执行安装命令时报如下错误怎么办?

> **FAILED! system() or exec() function is disabled!**  
> **Please run command:** php -d disable_functions='' index.php install

请按照提示执行命令： `php -d disable_functions='' index.php install` 即可  

Q. 执行报错

> **Failed to migrate database, you can try it manually:** ./Package/bin/phinx migrate

请运行命令： `./Package/bin/phinx migrate`

Q. 安装后访问报错
> **mkdir(): File exists**

请下载 资源包 并解压到 根目录 的 Resource 文件夹内，并且 Data 拥有读写权限

Q. 使用套餐卡后不无效/不启用等相关问题
> 1. 请检查套餐卡添加时的附加参数是否正确(若为套餐等级，必须为大些字母！)  
> 2. 检查该用户本月流量是否已经超出  
> 3. 若都检查后依旧无果，请发`issue`并注明情况

Q. 程序怎么导入 数据库文件？  

> 1. 程序不需要用户手动导入数据库，只需要在程序目录执行 `php index.php install` 即可自动管理程序数据库结构及数据版本。  

Q. 如何修改站点名，LOGO  

> 1. `shadowsocks-panel/Data/Config.php` 目录中配置文件修改 `SITE_NAME` 配置项  
> 2. `LOGO` 请自行修改 `Resource/当前主题名/images/` 相关`PSD`的源文件  
> 3. 本资源路径含有时效性问题, 若路径不对, 请自行`审查元素`确定资源文件所在位置  

Q. 计划任务配置了后台没执行怎么办?

> 1. 检查是否启动了`crond`服务  
> 2. 检查是否`cron` 配置域名/cron 地址错误  
> 3. 若开启了`https` 请一定要修改`cron`地址为`https`的地址  
> 4. 使用浏览器手动访问 `domain.com/cron` 看是否返回 `ok`，若报错，请提交报错信息。  

Q. 新安装的面板默认管理员是?

> 1. 程序没有默认管理员，第一个注册的账户会成为管理员。  
> 2. 管理员可以在后台`用户管理`中 设定用户为管理员  
> 或者在数据库表`admin`中 新增记录，`uid`字段为用户的uid  

Q. 程序邮件系统怎么配置?

> 后台管理 系统管理 邮件系统  
> 请选择一种适合的邮件发送方式  
> 目前支持： **标准SMTP**, **PHP内置函数**, **MailGun代发**, **阿里云邮件列队**  
> 配置完毕后请进行一次 `测试邮件发送` 测试邮件有2封，若只收到一封，请查看`计划任务`是否正常运行  

Q. 如何 关闭/开启 注册邮箱验证

> 后台管理 系统设置 注册邮件验证 开关 关闭即可。

Q. 套餐等级流量如何配置

> 后台管理 系统设置 ，最低单位 `GB` 不建议设定为 `0`  

Q. 账户到期了或者流量超过了会自动停用吗?

> 账户到期/超过流量时，一般5分钟左右，系统会将该账户临时停用，并发送一条**到期提示邮件**给用户

Q. 访问网站显示如下内容怎么解决?

> Sorry, This page is not available due to incorrect server configuration.

答：
> 请修改 nginx 配置文件中， 站点根目录 `root` 路径为`shadowsocks-panel/Public` 而不是 根目录。  
> 注意！`Public` 下的 `index.php` 为站点入口，不是 `shadowsocks-panel/index.php`！

Q. 可以从 `orvice/ss-panel` 迁移到本面板吗?

> 不行，暂不支持。

Q. 可以导出卡号和邀请码吗?

> 后台 卡号管理列表/邀请码列表 新增按钮旁边有一个 `XLS按钮` 单击即可导出列表的内容。

Q. 安装时出现下载资源错误怎么办？
在执行 php index.php install过程中，最后一步会询问是否下载一个资源文件。输入y后，有时会出现下载超时错误：
```
Do you want to install a resource file? (y or n): y
Now installing resources...
Deleting old resources...  
Done.
Downloading resources...
FAILED!
Operation timed out after 9817 milliseconds with 2424642 out of 3789067 bytes received
FAILED
Downloading...FAILED!
Operation timed out after 9200 milliseconds with 2880344 out of 3789067 bytes received
```
表明资源文件未下载完就超时了。
> 这是因为 index.php 中的download函数中为curl设置的超时时间只有10秒，在网速比较慢的时候，下载资源文件超过10秒就会出现这个错误。
> 解决方法是在 index.php 中搜索这样一行代码  
>     curl_setopt($ch, CURLOPT_TIMEOUT, 10);  
> 将其中的“10”改为比较大的数字，比如60。这样，超时时间就从10秒变为60秒了。

-----------
猎奇问题合集  
Q. shadowsocks-panel 面板数据库安装在哪?

> 1. 在你的数据库里
> 2. 或者 在你的服务器/虚拟主机里

Q. 主页可以换吗/主页怎么改?/主页音乐怎么改? 

> 1. 别问我
> 2. 自己去学`html`

_其余待补充_