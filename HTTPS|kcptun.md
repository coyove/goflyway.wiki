`1.3.0a`

## KCP
传入`-U kcp`命令让goflyway底层使用kcp协议传输。该命令必须同时在客户端和服务端打开，只支持goflyway的默认传输方式。

打开后两端会出现大量错误，这是正常现象。可使用`-lv off`关闭错误输出。

## HTTPS
传入`-U https`命令让goflyway底层使用https协议传输。使用该命令后goflyway仍会在此基础上二次加密数据流，所以会有性能浪费。该命令的主要意义是可以让服务端使用HTTPS反代。

服务端启动需要同目录下存在ca.pem和key.pem，或者可以使用`-autocert www.abc.com`通过LE自动获得证书，注意在这种情况下goflyway会自动监听443和80端口，不可更改。