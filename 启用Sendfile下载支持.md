启用sendfile模式后，可大大降低用户下载文件时服务端的压力，目前本功能仅对本地类型策略有效。使用前请先在后台-设置-杂项中启用`X-Sendfile`传输模式，并根据你使用的服务器软件选择正确的Header，并更改服务器配置：

Apache
---
1. 到https://www.apachelounge.com/download/ 下载并安装`mod_xsendfile`
2. 在站点配置文件中加载并启用模块：
```
LoadModule xsendfile_module modules/mod_xsendfile.so
XSendFile On 
XSendFileAllowAbove On
```

注：如果下载下载的文件为空文件，则说明后台`Sendfile Header`选项 选择有误。若

Nginx
---
在站点配置文件中添加
```
location /protected_files {
    internal;
    #此处为public/uploads目录的绝对路径
    alias  /home/wwwroot/file.cloudreve.org/public/uploads/;
}
```