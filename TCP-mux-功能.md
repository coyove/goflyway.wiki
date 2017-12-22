TCP mux功能目前还在gdev分支下，基于另一个项目[tcpmux](https://github.com/coyove/tcpmux)而成。

用户可以限定客户端到服务端的最大TCP连接数，使流量平均分配到这些连接上。因为减少了握手时间，所以一定程度上可以优化传输的速度（tcpmux还是需要两次握手的，当然激进一点的话确实可以省略，完全通过timeout来控制）。

客户端使用`-mux N`开启mux功能，N为连接数。服务端使用`-mux 1`打开。