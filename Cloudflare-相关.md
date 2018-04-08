当客户端指定`-up=cf://host:80`时，goflyway实际上会自动将其转换为：
```
-up=ws://host:80/host:80
```
cf标记不过是上述的简写而已。ws命令的含义为：
```
ws://a_host:a_port/b_host:b_port
使用websocket协议连接a_host，其会转发我们连接b_host的请求
```

自1.2.0a版本以后，android端亦已支持cloudflare的连接，但是因为该客户端本质只是修改了ss的安装包，所以从ui上并不能直接体现出相关设置。若要使用，请遵循以下步骤：

1. 服务器地址一栏请填写**服务端ip地址而不要使用cf的地址**，端口号请填写服务端端口+50000，如原端口80，则输入50080；
2. 服务端启动命令请添加：`-answer="ws://cf_ip:80/server_host:80"`，因为dns解析的原因，这里的`cf_ip`请填入**cf加速的ip而不是域名**。例如加速域名`cf.example.com`，那么请ping这个地址得到加速ip填入`cf_ip`（大陆一般是104开头），将`cf.example.com`填入`server_host`。