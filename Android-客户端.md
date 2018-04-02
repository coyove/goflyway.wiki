[shadowsocks-android](https://github.com/shadowsocks/shadowsocks-android/)的内部实现主要是调用ss-local等native程序，所以通过替换这些程序为goflyway，我们可以借用ss安卓前端的GUI进行管理。

apk安装包请在releases页面中下载，当前版本v1.1.0a-apk。

目前这只是一个实验性质的计划，本身存在很多限制。简单的说界面设置里只有“服务端”，“远程端口”和“密码”三项设置有效，并且：
1. 只支持arm64版本
2. 只支持全局VPN（可以通过“分应用VPN”只让特定的APP使用VPN）
3. 不支持DNS转发

最后需要注意的是，由于只是单纯的替换文件重新打包，如果您的系统里已经存在原版的shadowsocks客户端，那么最好先卸载再安装本客户端。