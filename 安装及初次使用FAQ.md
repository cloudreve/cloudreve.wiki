> 本页列举出安装过程中及安装后的初次使用可能遇到的一些问题及解决方案。

**1.Composer安装Cloudreve时提示`The requested PHP extension ext-XXX * is missing from your system`**

  这是PHP扩展未达到要求所致，Cloudreve需要`curl`、`fileinfo`、`gd`扩展支持，请先安装并启用这些扩展。

**2.安装成功后页面`404`/`No input file specified`.**

  URL重写规则未配置好，请检查。

**3.安装后首页提示“遇到错误”**

 请依次检查：
  * `application/database.php`是否存在，如果不存在请手动创建写入数据库信息
  * `runtime`及其子目录是否有写入权限
  * 其他原因，编辑`application/config.php`打开debug模式，查看详细报错

**4.头像无法显示/本地策略图像无法预览**

检查fileinfo扩展是否被安装并启用

**5.本地存储策略文件上传到4mb时卡住**

`public/uploads/chunks`目录没有写入权限，请分配写入权限

**5.使用云存储策略时回调失败/获取的文件外链URL不对**

依次检查：
* 后台-设置-基本设置中的站点URL是否正确
* 服务器时间是否正确
* 有些服务器可能会将Authorization头自行解析掉，比如apache2，因此需要设置成不解析这个头部。以apache2为例，具体设置方法请参考 [https://help.aliyun.com/document_detail/31927.html?spm=a2c4g.11186623.6.637.wPbiue](https://help.aliyun.com/document_detail/31927.html?spm=a2c4g.11186623.6.637.wPbiue)
* Cloudreve应用是否能被外网访问

**6.开启二步验证时的二维码无法显示**

执行
```
composer require phpgangsta/googleauthenticator:dev-master
composer require endroid/qrcode
```
