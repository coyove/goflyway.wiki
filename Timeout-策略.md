TCP连接默认空闲20秒后就会被关闭，该值可以使用`-close-after N`设定。不**及时**关闭连接可能导致`too many open files`错误，但实际上Windows和Linux的文件（句柄）数上限足够大，所以保持默认设定就够了。

（一般情况下通用代理程序是无法100%确定何时可以安全关闭连接的，所以在早期goflyway甚至不会主动关闭连接而是等待目标网站断开）

但在macOS上，最大打开文件数的上限默认只有256，所以非常容易出现errno 24 too many open files错误（比如一次性打开几十个标签页）。如果您经常遇到这个错误且不想费力设置`ulimit -n`的话，可以开启TCP连接复用，详情请参考[这里](https://github.com/coyove/goflyway/wiki/TCP-mux)