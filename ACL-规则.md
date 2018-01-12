:exclamation: gdev only

目前goflyway的代码已基本兼容shadowsocks所用的ACL路由规则，使用命令`-acl <acl_config>`开启。

需要注意的是goflyway默认打开`[remote_dns]`，如果需要禁止该功能，需要在文件中显式加上`[local_dns]`。

服务端不支持该项功能。

一些ACL资源：

https://github.com/shadowsocks/shadowsocks-libev/blob/master/acl/

https://github.com/ACL4SSR/ACL4SSR