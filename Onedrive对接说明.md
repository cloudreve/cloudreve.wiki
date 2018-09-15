## 启动Cloudreve任务队列

由于Onedrive策略上传方式为服务器中转，需要额外再服务器上运行一个任务处理进程。

1. 进入Cloudreve程序根目录；
2. 执行以下命令；
```bash
php task run
```
3. 如果屏幕上打印出`Cloudreve tasks processor started.`，则任务队列已经成功启动；
4. 使用`nohup`、`screen` 或其他方式使其在后台运行；
5. 你可以同时运行多个队列以加快任务处理速度，方法同上。

## 配置Onedrive上传策略

1. 前往Cloudreve后台 - 上传策略 - 添加 - Onedrive
2. 点击位于 `应用 ID（Client ID）` 一项左侧的超链接，跳转并登录微软账户创建应用
3. 复制上一步微软给出的应用机密和应用ID，并填写到上传策略表单中
4. 继续填写其他信息，点击“保存并继续”
5. 跳转到Onedrive授权页后，登录你要用于存储的Onedrive账号(暂不支持国内世纪互联版)，授权应用即可

## Q&A

1. Onedrive策略哪些步骤是直传。那些需要经过服务器？

    上传是经过服务器中转，下载不经过服务器。

2. Onedrive策略是否支持离线下载？

    支持。

3. 绑定账号时报错`The reply uri specified in the request isn't using a secure scheme.`

    站点必须启用HTTPS，并在基本设置-站点URL中更改为正确的HTTPS链接，保存后重新点击添加上传策略页面中的链接创建应用并绑定账号